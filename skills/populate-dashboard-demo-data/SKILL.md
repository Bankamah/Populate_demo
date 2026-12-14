---
name: populate-dashboard-demo-data
description: "Post demo 'Play Media' analytics events for movies and TV shows to a CORE Satellite over HTTP, so the backend Dashboard's Top Movies / Top TV Shows widgets have data. HTTP only: it never reads the repo, never runs console/yii, docker or psql; it prints the console commands for the developer to run. Use when: the dashboard is empty, demoing the dashboard, generating demo analytics. Runs only when invoked as /populate-dashboard-demo-data."
argument-hint: "url=<satellite base url> [movies=5] [tv-shows=5]"
disable-model-invocation: true
allowed-tools: Bash, AskUserQuestion
---

# Populate Dashboard with Demo Data

Automates the event-posting part of the Confluence process
[Populate Dashboard with Demo Data](https://sourcetoad.atlassian.net/wiki/spaces/CORE/pages/2241724526).

**Before doing anything else:** if you are currently in plan mode, output only this message and
nothing else — "This skill cannot run in plan mode. Please switch to ask mode and try again." —
then stop.

## Scope: HTTP only

This skill talks to the Satellite through two public HTTP endpoints and nothing else.

- **Never** read files from the repo (`.env`, code, migrations), run `console/yii`, `docker`,
  `psql`, or `git`. The developer runs every console step themselves; this skill only prints them.
- Its only tools are `curl` and `jq` through Bash, plus `AskUserQuestion`.
- It works from any directory, so it can live in a separate skills repo or plugin.

## Facts the payload relies on

- The Top widgets count event type **Play Media** (`type_id` 2) for identifier **Movies**
  (`identifier_id` 6) or **TV Show Episodes** (`identifier_id` 5), dimension **Digital Media**
  (`dimension_type_id` 17), over the **last 7 days**. Items are ranked by distinct events, then
  event count, then summed value, so posting an item more times ranks it higher.
- `identifier_target_id` must be a real movie ID or TV show **episode** ID on that Satellite.
  Episodes roll up to their show. Unknown IDs are silently dropped from the stats.
- Timestamps more than 24 hours from the server's clock are reset to "now", so send the current
  UTC time.
- Events go to the **Satellite**. They reach the Station through sync.
- The endpoints used do not require an auth token.

## Step 1: Arguments and approval

Parse `$ARGUMENTS`:

- `url=` — Satellite base URL, no trailing slash, for example `http://satellite.docker` or
  `https://dragonfly.sourcetoadtest.com`. **Required**: if missing, ask for it. Never guess it.
- `movies=N` — distinct movies to rank, default 5
- `tv-shows=N` — distinct TV shows to rank, default 5

If the host is anything other than `*.docker` or `localhost`, it is a deployed ship. The project
rules require explicit approval for each call to a deployed station or ship. Use
`AskUserQuestion` to state the host, the two read-only GETs of Step 2, and the number of POSTs
Step 4 will send (`movies·(movies+1)/2 + tv-shows·(tv-shows+1)/2`). Ask once now for the GETs, and
again in Step 3 before posting. Stop if the answer is no.

## Step 2: Pick the media (read-only GETs)

```bash
D="$(mktemp -d)"
curl -sf "${URL}/api/v1/entertainment/movie/"   -o "$D/movies.json"
curl -sf "${URL}/api/v1/entertainment/tv-show/" -o "$D/tv.json"
```

Both return `{"success":true,"data":[...]}`. Pick published items that have a poster
(`media_url`), shuffled. `awk` does the shuffle because macOS has no `shuf`:

```bash
jq -r '.data[] | select(.published == true and (.media_url // "") != "") | [.id, .title] | @tsv' \
  "$D/movies.json" | awk 'BEGIN{srand()} {print rand() "\t" $0}' | sort -n | cut -f2- \
  | head -n "$MOVIES" > "$D/movies.tsv"

# one episode per show: the first entry of .season[] is an episode, and its .id is the episode id
jq -r '.data[] | select(.published == true and (.media_url // "") != "" and (.season | length) > 0)
       | [.season[0].id, .name] | @tsv' \
  "$D/tv.json" | awk 'BEGIN{srand()} {print rand() "\t" $0}' | sort -n | cut -f2- \
  | head -n "$TV_SHOWS" > "$D/tv.tsv"
```

If a list is shorter than asked, say so and continue with what exists. If it is empty, stop: the
Satellite has no media to rank. If a GET fails or returns something other than JSON with
`success: true`, report the status and body, and stop.

## Step 3: Confirm the plan

Show a table of the chosen titles with the plays each will get: the i-th item in a list gets
`N - i + 1` plays, so the first title ranks on top. For a deployed ship, get the second approval
here with `AskUserQuestion` before any POST.

## Step 4: Post the events

```bash
post_event() { # $1 identifier_id (6 movie | 5 episode), $2 target id, $3 title
  local ts; ts=$(date -u +%Y-%m-%dT%H:%M:%S.000Z)
  curl -s --location --request POST "${URL}/api/analytics/analytics/analytic-event/" \
    --header 'Content-Type: application/x-www-form-urlencoded' \
    --data-urlencode "data={
      \"customer_id\": 9999999, \"device_id\": null, \"source\": 1,
      \"timestamp\": \"${ts}\", \"type_id\": 2, \"value\": 60,
      \"dimension_type_id\": 17, \"identifier_id\": $1,
      \"identifier_target_id\": \"$2\", \"identifier_target_name\": $(printf '%s' "$3" | jq -Rs .),
      \"crew\": 0, \"dimension\": null, \"error\": 0, \"error_message\": null
    }"
}

post_list() { # $1 identifier_id, $2 tsv file of id<TAB>title
  local n i=0 id title r
  n=$(wc -l < "$2" | tr -d ' ')
  while IFS=$'\t' read -r id title; do
    i=$((i + 1))
    for _ in $(seq 1 $((n - i + 1))); do
      r=$(post_event "$1" "$id" "$title")
      if [ "$(printf '%s' "$r" | jq -r '.success and .data' 2>/dev/null)" != "true" ]; then
        echo "FAIL [$title]: $r"; return 1
      fi
    done
    echo "ok  $title x$((n - i + 1))"
  done < "$2"
}

post_list 6 "$D/movies.tsv" && post_list 5 "$D/tv.tsv"
```

A successful POST returns `{"success":true,"data":true,...}`. On the first failure, stop and
report what was already posted, so a rerun does not double-count it.

## Step 5: Hand over the console steps

The skill stops here. Print these for the developer to run, adapted to the target.

**Local Docker stack:** run on the Satellite container, then on the Station container.

```bash
# Satellite
php console/yii analytics/stats/top-movies
php console/yii analytics/stats/top-tv-shows
php console/yii sync/sync/send --now
# Station: the local stack has no queue worker, so process the received sync by hand
php console/yii sync/sync/process --now
php console/yii analytics/stats/top-movies
php console/yii analytics/stats/top-tv-shows
```

**Deployed ship (for example Dragonfly):** queue workers and the scheduler run on the server, so
nothing is required. The scheduler sends sync every 2 hours, the Station processes it at 01:45,
07:45, 13:45 and 19:45, and both sides rebuild the stats at 00:15. To speed things up, the
developer can use the on-demand sync button in the Satellite backend, or run the same
`analytics/stats` commands through an ECS Exec shell.

The Top widgets read a stats cache that lasts one day; rerun the two `analytics/stats` commands
to refresh it.

## Step 6: Schedule widgets (UI only)

The other two dashboard widgets render only on the Satellite and show at most 3 upcoming items.
They are set up in the backend UI. Tell the developer:

- **Upcoming Events Today**: with `USE_DAILY_SCHEDULE_FOR_UPCOMING_EVENTS=false`, it reads Viking
  Daily events at `/backend/client/vikingDaily/event/index`. With `true`, it reads Daily Schedule
  events at `/backend/dailySchedule/event/index`, and both the event and its day must be
  published. Either way, the start time must be today and later than now.
- **Theater Schedule**: `/backend/client/theater/schedule/view`. It needs a venue, a presentation
  and a schedule entry with a future start time.

Entries should start a few hours ahead, because the widgets hide anything earlier than now.

## Step 7: Summary

Report the target URL, each title with its play count, any failure or skipped item, and the
dashboard URL `${URL}/backend/system-information/dashboard`. Then repeat the console steps from
Step 5 for the developer to run.

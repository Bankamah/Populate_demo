# Populate_demo

A Claude Code skill that fills the CORE backend **Dashboard** with demo data. It posts
"Play Media" analytics events for movies and TV shows to a Satellite, so the Top Movies and
Top TV Shows widgets have something to show.

It is the automated version of the Confluence page
[Populate Dashboard with Demo Data](https://sourcetoad.atlassian.net/wiki/spaces/CORE/pages/2241724526).

## What it does and doesn't do

- Talks to the Satellite over HTTP only, with `curl` and `jq`.
- Picks published movies and TV shows from the Satellite's public entertainment API.
- Posts weighted events so the ranking on the dashboard is predictable.
- **Does not** read the core repo, run `console/yii`, `docker` or `psql`. It prints the console
  commands for you to run yourself.
- Asks before every call to a deployed host such as Dragonfly.

## Install

Inside Claude Code:

```
/plugin marketplace add Bankamah/Populate_demo
/plugin install populate-demo@populate-demo
```

The repo is private, so you need read access to it on GitHub.

## Use

```
/populate-demo:populate-dashboard-demo-data url=http://satellite.docker
/populate-demo:populate-dashboard-demo-data url=https://dragonfly.sourcetoadtest.com movies=5 tv-shows=5
```

| Argument | Default | Meaning |
|---|---|---|
| `url=` | required | Satellite base URL, no trailing slash |
| `movies=` | 5 | Number of movies to rank |
| `tv-shows=` | 5 | Number of TV shows to rank |

Needs `curl` and `jq` on your machine.

## After it runs

The skill finishes by listing the console commands for your environment.

- **Local Docker stack:** run the `analytics/stats` and `sync/sync` commands it prints, on the
  Satellite and then the Station container.
- **Deployed ship (Dragonfly):** nothing is required. The server's scheduler syncs and rebuilds
  the stats on its own, at the latest by the next day. The on-demand sync button in the backend
  speeds up the sync.

The Upcoming Events Today and Theater Schedule widgets are set up by hand in the backend UI.
The skill explains what each one needs.

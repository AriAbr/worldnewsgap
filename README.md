# worldnewsgap data

Everything the site shows, plus the NYT's days it no longer shows, as the
Fetch data workflow last fetched it. This branch holds data only and shares no
history with `main`. The Fetch data workflow (`fetch_data.yml` on `main`)
checks it out at `var/data`, fetches anything missing and pushes it back, so
it stays complete by itself. To get it locally, from the main checkout:

```bash
git fetch origin data
git worktree add var/data data
```

`gdelt/` holds each day's mentions per outlet domain, as `manage.py fetch_gdelt`
caches them: one JSON file per finished day since GDELT 2 began (2015-02-19), in
a folder per year: `gdelt/2024/2024-03-01.json`.

`nyt/` holds the New York Times's mentions in the same shape, as
`manage.py fetch_nyt` caches them from the NYT's own APIs: one JSON file per
finished day since 2015-02-19, `nyt/2024/2024-03-01.json`. Only the counts are
kept; nothing the NYT's APIs return is stored.

The NYT is shutting down its developer APIs, so its days stop at 2026-12-31
(`nyt.LAST_DAY`): nothing after that will be added. The site no longer shows
the NYT. Its days stay here as a record.

`benchmarks/` holds the population, GDP and conflict-deaths figures the site
compares against, as `manage.py fetch_benchmarks` last fetched them. The
Fetch data workflow refetches them on every run and pushes any change.

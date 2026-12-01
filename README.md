<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Query Jira Issues, Sprints and Confluence Pages in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-jira/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-jira/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-jira/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-jira?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/jira/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-0BSD-blue" alt="License: 0BSD"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-jira</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

Atlassian Jira (Cloud **and** Data Center) and Confluence Cloud as SQL, read-only. Your
`WHERE` clauses become JQL and CQL, and only the columns you select are fetched. Use it
for issue analytics, cycle time from the changelog, sprint reporting, worklog totals and
documentation audits.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/jira/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'jira' AS jira (
  TYPE vgi,
  LOCATION 'github-auto://Query-farm/vgi-jira'
);

-- The issues() result columns (binds only; create an atlassian secret and
-- drop LIMIT 0 for rows)
SELECT key, title, state, status, assignee, created_at
FROM jira.main.issues()
LIMIT 0;

-- The pages() result columns (binds only; create an atlassian secret and
-- drop LIMIT 0 for rows)
SELECT id, space_key, title, last_modified_at
FROM jira.confluence.pages()
LIMIT 0;

-- Runbooks in a space (space and label become CQL)
SELECT title, last_modified_at
FROM jira.confluence.pages()
WHERE space_key = 'OPS' AND list_contains(labels, 'runbook')
ORDER BY title;
```

## Documentation

- **[Orchard: Query Jira Issues, Sprints and Confluence Pages](https://query.farm/products/orchard/connectors/jira/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/jira/#catalog): the full list of functions and tables with their arguments and columns.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```bash
make test-unit                 # bun unit tests (JQL quoting, ADF/storage text, paging, backoff)
make test-sql                  # test/sql/jira.test through Haybarn 2.0 (stdio)
make test-sql TRANSPORT=http   # …over HTTP (also: launch)
make check                     # everything CI runs
```

## License

0BSD, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm

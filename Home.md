# velruna

Persistent, provenance-carrying memory for AI agents (and humans): an
OpenSearch-backed MCP server plus a CLI. It stores facts you or an agent have
verified — file locations, endpoint and config values, behavior — with the
evidence, the observation time and an append-only history, so the same thing is
not re-verified over and over.

It is an advisory memory with an audit trail, not an oracle.

The documentation lives in the repository. **This wiki is only an index.**

## Start here

| Page | What it covers |
| --- | --- |
| [README](https://github.com/NemoNobody/velruna) | what it is, non-goals, quick start (20-second demo), why OpenSearch |
| [Setup](https://github.com/NemoNobody/velruna/blob/master/docs/setup.md) | OpenSearch node, config and credentials/keyring, least-privilege store user |
| [How velruna works](https://github.com/NemoNobody/velruna/blob/master/docs/how-it-works.md) | storage model, journal, staleness, write order, secret guard |
| [MCP server](https://github.com/NemoNobody/velruna/blob/master/docs/mcp.md) | registering it in clients, the tool surface, verifying it works |
| [Testing](https://github.com/NemoNobody/velruna/blob/master/docs/testing.md) | unit and integration suites, live smoke, version matrix, keyring |
| [Dashboard](https://github.com/NemoNobody/velruna/blob/master/docs/dashboard.md) | optional OpenSearch Dashboards overview |
| [Backup & restore](https://github.com/NemoNobody/velruna/blob/master/docs/backup.md) | snapshot and restore the store |
| [Security policy](https://github.com/NemoNobody/velruna/blob/master/SECURITY.md) | reporting vulnerabilities, secret guard, plaintext-by-design scope |
| [Changelog](https://github.com/NemoNobody/velruna/blob/master/CHANGELOG.md) | release notes |
| [Contributing](https://github.com/NemoNobody/velruna/blob/master/CONTRIBUTING.md) | ground rules, development, pull requests, releases |
| [License](https://github.com/NemoNobody/velruna/blob/master/LICENSE) | Apache-2.0 |
| [Code of Conduct](https://github.com/NemoNobody/velruna/blob/master/CODE_OF_CONDUCT.md) | Contributor Covenant 2.1 |

## Ask, suggest, show

Questions, ideas and setups live in
[Discussions](https://github.com/NemoNobody/velruna/discussions) — Q&A, Ideas,
Show and tell. Bugs and concrete, well-scoped requests belong in
[Issues](https://github.com/NemoNobody/velruna/issues). Security problems never
go public: see the [security policy](https://github.com/NemoNobody/velruna/blob/master/SECURITY.md).

## Status

`v0.8.8` — first public release under this name (published as `memento` up to
v0.8.6). Pre-1.0: the CLI and the MCP tool surface may still change.

Releases: <https://github.com/NemoNobody/velruna/releases>

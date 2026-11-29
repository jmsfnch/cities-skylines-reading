# Reading, UK for Cities: Skylines

An open project to build a geographically faithful, playable model of Greater Reading for the original Cities: Skylines (2015). Its purpose is to explore transport changes in a game sandbox, not to make validated traffic predictions. The target is left-hand traffic and no paid DLC, runtime mods, or custom assets unless an explicitly documented compromise is approved.

**Status:** feasibility research only. There is no playable map, saved city, importer or release yet. Importer compatibility, extent, tile access and all asset dependencies remain unverified. Once the public repository exists, GitHub issues are the authoritative record of work and status.

## Using the project

There is currently nothing to install in the game. Development requires a PC copy of the original game for the planned import and clean-load tests; exact versions and development tools will be recorded when tested. See [feasibility research](docs/feasibility.md), [data and licensing](docs/data.md), and the [proof-of-concept protocol](docs/proof-of-concept.md).

## Principles

Prioritise terrain, waterways and the connected transport network before detailed urban development. Preserve the baseline separately from experiments. Keep data transformations reproducible, document deviations, and verify every published map or save with DLC and development mods disabled. A simulation result is not a real-world traffic forecast.

## Licence

Original project code is MIT licensed; see [LICENSE](LICENSE). Third-party data, game content, mods and derived datasets retain their own licences; see [data provenance](docs/data.md). No third-party data or game assets are included at present.

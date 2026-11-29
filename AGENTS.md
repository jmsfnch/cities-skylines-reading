# Repository guidance

- Target the original PC Cities: Skylines, with left-hand traffic, no paid DLC and no mandatory runtime mods or custom assets unless explicitly approved.
- GitHub issues are the authoritative development status. Link changes and commits to their issues; use milestones for related work. Do not maintain parallel status checklists in documentation.
- Keep source data separate from generated artifacts. Record exact source, version, download date, licence, CRS, processing commands and checksums for each dataset and release. Never commit proprietary game files or unreviewed third-party downloads.
- Preserve network topology, one-way direction, grade separation and source identifiers during processing. Validate boundaries, projected coordinates and horizontal and vertical units.
- Record meaningful decisions, uncertainties and deviations. Do not choose an importer, final extent, tile mod, or building-generation method without evidence; consult the owner before major irreversible decisions or substantial departures.
- Validate a clean base-game load and runtime before claiming compatibility. Record game version, DLC, mods, assets, inputs, steps and results. Keep experimental saves separate from the canonical baseline.
- Use focused commits referencing issues; test changed transformations and document reproducible commands. Respect original data licences separately from the code licence.

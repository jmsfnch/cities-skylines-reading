# Feasibility research

Research reviewed 29 November 2026. This is an initial desk assessment, not an in-game validation.

## Map scale and coverage

GeoSkylines' published research describes 1,920 m tiles and a 9 × 9 terrain, 17.28 km across; the central 5 × 5 is 9.6 km across. The original base game normally permits purchase of only nine of the central 25 tiles, about 33.18 km² in total; these can form different contiguous shapes, so a 3 × 3 square is only one possible shape. [Research paper](https://tustorage.ulb.tu-darmstadt.de/bitstreams/4293901b-9b42-4776-a15f-0f745e9e4a02/download); [community mapping guide](https://steamcommunity.com/sharedfiles/filedetails/?id=1782964859). Treat dimensions and all tile and editor behaviour as hypotheses for the installed game version until measured.

A full terrain extent is not equivalent to nine editable or simulated tiles. Test map editor placement, outside connections, simulation and clean save loading independently; a mod used during construction may still leave a save dependent on it. Options for an informed later decision: a smaller 1:1 nine-tile core; full terrain with a smaller playable core and limited surroundings; scaled-down geography; or expanded tiles with a documented runtime mod. Compare actual named locations and road connections against these options before requesting a decision. No final extent or tile policy has been chosen.

## Import candidates

[GeoSkylines](https://github.com/gonzikcz/GeoSkylines) targets the original game and describes WKT/CSV imports for roads, bridges, one-way roads, names, waterways, buildings and zones, with manual fixes and water sources. It says the mod can be switched off after use, but this is not evidence that our save is clean or that the latest installed game is supported. Record exact source commit, binary, dependencies and licences; test on a disposable save. Its road method recommends the game rather than map editor. Examine its coordinate conversion, junction merging, bridge and asset mapping before adopting it.

[Open Cities Map](https://github.com/NanidDev/Open-Cities-Map) is another original-game OSM road importer, a narrower comparison candidate. Neither project has been verified against the installed current game version or evaluated for maintenance by a pinned revision. A CS2 importer is not interchangeable. Avoid committing to a custom importer before a small comparative test.

## Proposed workflow, provisional

Acquire versioned data and a boundary; transform horizontal coordinates consistently (candidate British National Grid EPSG:27700, then translate a measured centre into game metres); retain original IDs and datum metadata. Validate coordinate transformation and vertical datum rather than assume that horizontal and height reference systems coincide. Prepare terrain using a ground DTM, document resampling, vertical scaling and heightmap encoding after testing the editor. Extract OSM roads/waterways/rail, retain grade, direction and junction identifiers, clip without disconnecting junctions, and map only to known base-game prefabs. Test import and save/reload on a tiny sample before scaling. Compare topology and geometry with input, then verify a clean profile without development mods or DLC. Separate builds from experiments and record deviations.

## Unknowns

Current game build, tool version compatibility, accessible game installation, actual Reading LiDAR coverage and bathymetric gaps, extent fit, game object limits, water behaviour, road prefab availability, population and simulation capacity, transport data licensing, and clean-save behaviour require measurements. Do not treat a published theoretical object limit as an achievable city size.


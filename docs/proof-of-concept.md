# Smallest useful import experiment

Use a disposable test map and save, not the canonical city. Select a small real junction near central Reading, with a bridge or grade-separated crossing if possible, a named one-way road and at least one connected ordinary junction. Record the exact boundary after examining OSM; avoid claiming that a sample has been acquired. A few hundred metres is enough to expose coordinate, topology, direction and naming failures.

1. Record game build, platform, enabled DLC/mods/assets, candidate importer source commit, binary hash and input dataset snapshot and licence. Install only into a controlled development profile.
2. Prepare a tiny extract with node IDs, road names, direction, bridge/layer tags and a documented centre and CRS. Inspect junction topology, geometric scale and conversion to the import format. Keep the unaltered input and commands/checksums.
3. Import using a candidate tool and document exact steps, errors, segment counts and differences. Confirm shared junctions connect, separated crossings stay separated, the one-way direction and name are correct, and compare positions against source geometry. Save and exit.
4. Restart the game with importer and other non-base mods/assets and paid DLC disabled. Load and save again, observe missing assets/errors and test routing through the junction with left-hand traffic. Record whether it loads, simulates and remains editable. Test water/terrain separately before claiming those work.
5. Repeat with a second candidate if practical. Capture screenshots, exact settings, discrepancies and a repeatable manifest. A failed or untested step is not a pass.

This identifies a minimal import test; no actual game import, clean-load test or compatibility claim has yet been performed. Publication requires review of data rights and source attribution.

# innate-sim-assets

Published simulation asset bundles for [innate-os](https://github.com/innate-inc/innate-os): apartment collision hulls, room meshes, SDF shells, nav map, and robot/viewer assets.

Bundles are content-addressed (`sim-assets-<sha256[:12]>`) and reproducible; `./innate-sim up` downloads the one pinned by `sim/sim-assets.lock` and verifies its checksum. Regenerate with `sim/tools/` and republish with `uv run tools/publish_assets.py --publish` from the innate-os checkout.

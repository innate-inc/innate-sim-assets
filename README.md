# innate-sim-assets

Published simulation asset bundles for [innate-os](https://github.com/innate-inc/innate-os): apartment collision hulls, room meshes, SDF shells, nav map, and robot/viewer assets.

Bundles are content-addressed (`sim-assets-<sha256[:12]>`) and reproducible; `./innate-sim up` downloads the one pinned by `sim/sim-assets.lock` and verifies its checksum. Regenerate with `sim/tools/` and republish with `uv run tools/publish_assets.py --publish` from the innate-os checkout.

## Rebuilding from CI

The **Rebuild sim assets** workflow (`workflow_dispatch`) does the same thing on a runner, so a rebuild no longer depends on one laptop having the right store. Inputs:

| input | default | meaning |
| --- | --- | --- |
| `innate_os_ref` | `main` | innate-os ref to build from |
| `rebake` | `false` | re-run the CoACD room decomposition (slow) instead of reusing the seeded hulls |
| `publish` | `false` | publish a release here; off means build + verify only |

It defaults to a **dry run**, which is also a reproducibility check: the tarball is deterministic, so building an unchanged checkout must reproduce the tag already pinned in `sim-assets.lock`. If it doesn't, something in the pipeline stopped being reproducible.

### Why it seeds from the previous bundle

The pipeline can't start from a clean checkout. `sim/assets`, `sim/viewer/public` and `sim/viewer/assets` are gitignored, and the raw inputs live only inside them — `split_apartment_obj.py` reads `sim/viewer/assets/apartment_obj/apartment.obj`, and `publish_assets.py` carries `public/models`, `public/robot` and `assets/apartment_obj` over "from the checkout". None of that is committed anywhere, so each bundle is built from the previous one.

The workflow therefore extracts the currently pinned bundle first (reusing the launcher's `ensure_sim_assets`, so the layout and checksum/path-traversal checks stay in one place). That's faithful to how a developer machine works, but it means "reproducible" is conditional on those carried-over inputs, not on anything in git. Putting the raw source geometry somewhere durable would make the chain self-contained.

### Publishing doesn't update innate-os

`publish_assets.py --publish` writes `sim/sim-assets.lock`, which belongs to innate-os. The workflow prints it in the run summary and uploads it as an artifact, but does not push it — that would need a cross-repo token. Copy it into innate-os and open a PR there; until that lands, `./innate-sim up` keeps fetching the previous bundle.

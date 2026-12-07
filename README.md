# aquatic-3d-assets-ci

Public GitHub Actions CI, 120-species 3D performance benchmark gate, WidgetKit lightweight compilation check, and screenshot release host for the private repository `CodeEagle/Aquatic3DAssets`.

## Workflows

- [`aquatic-3d-ci.yml`](.github/workflows/aquatic-3d-ci.yml):
  1. Checks out `CodeEagle/Aquatic3DAssets` via read-only Deploy Key (`AQUATIC_ASSETS_SSH_KEY`).
  2. Runs `swift test -c release` (`Aquatic3DAssetsTests`: 7 biomes, 120 closed 8-bone skeletal meshes, GPU/CPU skinning parity, PMREM, 64×64 wave PDE, Kawase bloom, Metal readiness).
  3. Runs `FishCatalogShowcase` to benchmark cold/hot bind build, 8-bone skinning throughput, and 7-biome scene rendering, and exports all 120 individual species PNGs + 7 biome contact sheets + 12-hero 4-view turntable.
  4. Runs `Scripts/fish_release_gate.py` and publishes all benchmark JSONs & screenshots to GitHub Releases on this public repository.
  5. Verifies `swift build -c release --target Aquatic3DAssets -Xswiftc -DKOI_WIDGET_EXTENSION` stays Jetsam-safe and warning/error free.

## Triggers

- Pushes to `main` build `Aquatic3DAssets` `main` and publish the benchmark release.
- Pushes to `claude/**` build the `Aquatic3DAssets` branch with the same name, so a change is verified before its pull request merges; these runs never publish a release.

## Trigger Manually

```bash
gh workflow run aquatic-3d-ci.yml -R CodeEagle/aquatic-3d-assets-ci --ref main
```

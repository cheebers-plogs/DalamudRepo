# cheebers-plogs' Dalamud Repo

Custom plugin repository for [Dalamud](https://github.com/goatcorp/Dalamud) (FFXIV plugin framework).

## Add in game

`/xlsettings` → Experimental → Custom Plugin Repositories → Add:

```
https://raw.githubusercontent.com/cheebers-plogs/DalamudRepo/main/repo.json
```

## Plugins

| Plugin | Source |
|---|---|
| Flip Scan | [cheebers-plogs/FlipScan](https://github.com/cheebers-plogs/FlipScan) |
| Tomestone Profit | [cheebers-plogs/TomestoneProfit](https://github.com/cheebers-plogs/TomestoneProfit) |
| Retainer Price Adjuster | [cheebers-plogs/RetainerPriceAdjuster](https://github.com/cheebers-plogs/RetainerPriceAdjuster) |

## Releasing a new version

1. Bump `<Version>` in the plugin's `.csproj` (and `AssemblyVersion` in its manifest JSON if hand-written).
2. Tag and push: `git tag vX.Y.Z.W && git push origin vX.Y.Z.W` — the Release workflow builds, zips DLL+manifest, and attaches it to a GitHub release named `<InternalName>.zip`.
3. Update this repo's `repo.json`: `AssemblyVersion`, both download links (new tag), and `LastUpdate` (Unix timestamp).
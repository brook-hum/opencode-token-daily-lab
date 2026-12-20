# OpenCode Token Daily — Cloud OTD Lab

云 OTD 实验室插件仓库（Ultra 版内置插件商店的唯一可信来源）。

Cloud OTD Lab — the plugin registry for **OpenCode Token Daily** (Ultra edition).
Each plugin ships as one GitHub Release whose asset is a zip containing `manifest.json` at the archive root.

## Plugins

| Plugin | Description |
| --- | --- |
| `gitee-update` | Gitee 更新源 — update-check fallback for mainland China |
| `model-prices` | 模型价格表更新 — list prices on the Models page |
| `data-export` | 数据导出 — export stats as JSON / CSV |
| `budget-alert` | 预算警戒线 — cumulative spend budget banner |
| `share-card` | 分享卡片 — render your Token journey as PNG |

## Conventions

- Release tag: `<plugin-id>-v<version>` (e.g. `gitee-update-v0.1.0`)
- Asset: `<plugin-id>-v<version>.zip`, `manifest.json` at zip root
- Only this repo's releases are installable (server-side allowlist)
- Frontend plugins only in this milestone; backend plugins are deferred

## Build

```powershell
powershell -File build-lab.ps1   # packs lab-plugins/* into dist-lab/*.zip
```

## Security

The host app verifies zip size (≤50 MB), guards against zip-slip, validates
`manifest.json` id/version, and installs plugins **disabled** — enabling always
requires an explicit confirmation dialog in the UI.

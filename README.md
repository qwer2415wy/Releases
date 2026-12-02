# Releases

星拓工作室 / NuAster 專案的建置與發佈。這裡只放建置流程，不放原始碼。

| 專案 | Workflow | 最新版本 | 所有版本 |
|---|---|---|---|
| vps-hub | `release-vps-hub.yml` | [vps-hub 0.4.0](https://github.com/qwer2415wy/Releases/releases/tag/vps-hub-v0.4.0) | [歷史版本](https://github.com/qwer2415wy/Releases/releases?q=vps-hub-v&expanded=true) |
| live-CC | `release-live-cc.yml` | [live-CC v1.5.1](https://github.com/qwer2415wy/Releases/releases/tag/live-cc-v1.5.1) | [歷史版本](https://github.com/qwer2415wy/Releases/releases?q=live-cc-v&expanded=true) |
| car-agent | — | [car-agent 0.4.0](https://github.com/qwer2415wy/Releases/releases/tag/car-agent-v0.4.0) | [歷史版本](https://github.com/qwer2415wy/Releases/releases?q=car-agent-v&expanded=true) |

> 「最新版本」欄是發版當下的連結；「所有版本」按時間排序，最上面一筆永遠是最新的。

## 發版

```sh
gh workflow run release-vps-hub.yml -R qwer2415wy/Releases -f version=1.2.3
gh workflow run release-live-cc.yml -R qwer2415wy/Releases -f version=v1.2.3
```

## 規則

- 建置記錄是公開的：會引用原始碼的指令一律把輸出導到不公開的檔案。
- 多個專案共用本 repo，不要依賴 `/releases/latest`；以標籤前綴辨認版本（`vps-hub-v`、`live-cc-v`、`car-agent-v`）。
- 需要的 secret：`TOOLS_DEPLOY_KEY`（唯讀取原始碼）。發佈用 workflow 內建的 token。

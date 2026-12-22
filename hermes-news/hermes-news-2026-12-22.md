# Hermes-Agent 每日情報 — 2026-12-22

> 資料來源涵蓋截至 2026-12-22 UTC 過去 24 小時內可查詢到的最新公開資訊。

---

## 1. 今日重點摘要

1. **過去 24 小時無新的穩定版；目前穩定版仍為 v1.0.8。** v1.0.8 於 12-20 08:07 發布（頁面顯示，未標時區），完整整理版說明仍延到 v1.1.0。（[Releases](https://github.com/NousResearch/hermes-agent/releases)）

2. **新增一個 v1.0.8 預發布 canary（12-21 07:32）。** 內容包含：核准卡片顯示實際收件人並拒絕「單次核准」重複使用、Desktop 通知匣改版、一般對話中可使用 computer-use、僅限預先核准的聊天模式、session 搜尋新增選用的 `recall_scope`。canary 為預發布，內容可能再變動。（[canary.20261221T065238Z-v1.0.8](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261221T065238Z-v1.0.8)）

---

## 2. LLM 串接實戰回報

過去 24 小時未查到第三方實戰回報，不予編寫。

唯一相關的 issue：Desktop 回合可能改用被限流的備援模型，而非使用者選定的模型（單一回報，未確認）。（[#174389](https://github.com/NousResearch/hermes-agent/issues/174389)）

---

## 3. 版本與 release 動態

| 版本 | 時間（頁面顯示，未標時區） | 說明 |
|------|----------|------|
| [canary.20261221T065238Z-v1.0.8](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261221T065238Z-v1.0.8) | 12-21 07:32 | 預發布；內容見上方 |
| **[v1.0.8](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.8)** | 12-20 08:07 | **目前最新穩定版**；416 個 PR |
| [v1.0.7](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.7) | 12-18 07:05 | 前一個穩定版 |

升級方式同前：CLI 執行 `hermes update`；Docker／Cloud 拉取 `nousresearch/hermes-agent:stable`。（[v1.0.8](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.8)）

---

## 4. 社群討論與已知問題

以下為 issues 清單最新幾筆，皆為單一回報，僅列標題，不代表已確認的普遍問題：

- [#174390](https://github.com/NousResearch/hermes-agent/issues/174390)：CLI 啟動時每個 workspace 成員都重新掃描已安裝套件，多出約 19.5 秒（P2 效能）。
- [#174387](https://github.com/NousResearch/hermes-agent/issues/174387)：Hermes Mobile 在 iPad mini 上畫面可顯示但按鈕無反應（P2 bug）。
- [#174371](https://github.com/NousResearch/hermes-agent/issues/174371)：排程（cron）執行結束後，Sessions 分頁仍顯示「進行中」（P2 bug）。
- [#174366](https://github.com/NousResearch/hermes-agent/issues/174366)：狀態列可無聲更改由管理員管控的核准模式（P2 bug）。
- [#174380](https://github.com/NousResearch/hermes-agent/issues/174380)：macOS 上 gateway 應等待其他 label 的 launchd 工作，而非另啟第二個 gateway（P3 bug）。

未查到可靠的第三方社群討論。完整清單見 [Issues](https://github.com/NousResearch/hermes-agent/issues?q=is%3Aissue+sort%3Acreated-desc)。

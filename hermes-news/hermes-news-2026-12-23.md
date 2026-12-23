# Hermes-Agent 每日情報 — 2026-12-23

> 資料來源涵蓋截至 2026-12-23 UTC 過去 24 小時內可查詢到的最新公開資訊。

---

## 1. 今日重點摘要

1. **過去 24 小時無新的穩定版；目前穩定版仍為 v1.0.8。** v1.0.8 於 12-20 發布，彙整 416 個 PR。（[v1.0.8](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.8)）

2. **新增 v1.0.8 預發布 canary（12-22 07:29，頁面顯示，未標時區），加入 Claude Opus 5.6 與 Sonnet 5.6 模型。** 另有 OAuth 供應商健康狀態即時通知（可一鍵重新整理）、FAL 模型系列的影片編輯／延伸支援、Desktop 的供應商 skill 來源，以及數項 gateway 修正。canary 為預發布，內容可能再變動。（[canary.20261222T064612Z-v1.0.8](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261222T064612Z-v1.0.8)）

---

## 2. LLM 串接實戰回報

### Claude
- 12-22 canary 的說明列出新增 Opus 5.6 與 Sonnet 5.6 支援；尚未查到使用者實測回報。（[release](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261222T064612Z-v1.0.8)）

### GPT / Gemini / 本地模型
過去 24 小時未查到第三方實戰回報，不予編寫。

---

## 3. 版本與 release 動態

| 版本 | 時間（頁面顯示，未標時區） | 說明 |
|------|----------|------|
| [canary.20261222T064612Z-v1.0.8](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261222T064612Z-v1.0.8) | 12-22 07:29 | 預發布；內容見上方 |
| [canary.20261221T065238Z-v1.0.8](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261221T065238Z-v1.0.8) | 12-21 07:32 | 預發布；核准卡片、Desktop 通知匣改版等 |
| **[v1.0.8](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.8)** | 12-20 08:07 | **目前最新穩定版** |

升級方式同前：CLI 執行 `hermes update`；Docker／Cloud 拉取 `nousresearch/hermes-agent:stable`。（[Releases](https://github.com/NousResearch/hermes-agent/releases)）

---

## 4. 社群討論與已知問題

以下為 issues 清單最新幾筆，皆為單一回報，僅列標題，不代表已確認的普遍問題：

- [#174944](https://github.com/NousResearch/hermes-agent/issues/174944)：Group Chat 房間隨歷史增長而無法使用（P2 效能）。
- [#174962](https://github.com/NousResearch/hermes-agent/issues/174962)：Android Mobile 顯示不明的「posted a card」參照文字，而非純文字內容（P2 bug）。
- [#174960](https://github.com/NousResearch/hermes-agent/issues/174960)：Kanban 中已被回收的嘗試所送出的 heartbeat，會延長取代它的嘗試之 claim（P2 bug）。
- [#174959](https://github.com/NousResearch/hermes-agent/issues/174959)：profile export 可能產生 import 會拒絕的逃逸符號連結（P2 bug）。
- [#174954](https://github.com/NousResearch/hermes-agent/issues/174954)：功能請求——核准提示加入 YES / NO / Skip 按鈕（P3）。

未查到可靠的第三方社群討論。完整清單見 [Issues](https://github.com/NousResearch/hermes-agent/issues?q=is%3Aissue+sort%3Acreated-desc)。

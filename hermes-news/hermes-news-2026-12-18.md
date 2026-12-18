# Hermes-Agent 每日情報 — 2026-12-18

> 資料來源涵蓋截至 2026-12-18 UTC 過去 24 小時內可查詢到的最新公開資訊。

---

## 1. 今日重點摘要

1. **過去 24 小時無新的穩定版；目前穩定版仍為 v1.0.6（12-16 23:03 發布，標示 Latest）。** 該版修正 Hermes Cloud 行動裝置推播在中繼模式下持續斷線的問題，並新增 Desktop 當機復原提示、行內圖片縮小與更清楚的 gateway 逾時訊息。（[releases](https://github.com/NousResearch/hermes-agent/releases)）

2. **新預發布版 canary.20261217T064500Z-v1.0.6（12-17 07:22）。** 新增可讓外掛呼叫 Nous Portal 的功能，修正 Bot Chat 標題處理與行動裝置／Nous 請求綁定，並包含多項 CodeQL 驅動的修正，避免內部診斷資訊與憑證預覽出現在日誌與錯誤訊息中。（[releases](https://github.com/NousResearch/hermes-agent/releases)）

---

## 2. LLM 串接實戰回報

過去 24 小時未查到第三方的 Claude／Gemini／本地模型實戰回報，不予編寫。

- **GPT／Codex**：12-17 00:03 的 canary 版已在 CLI、Desktop 模型選擇器與 Codex 路由加入 GPT-6.3 Astra Persistent 模式支援（預發布，見 [releases](https://github.com/NousResearch/hermes-agent/releases)）；此為前一日已報導內容，今日無新增。

---

## 3. 版本與 release 動態

| 版本 | 時間（依頁面顯示，未標註時區） | 說明 |
|------|----------|------|
| [canary.20261217T064500Z-v1.0.6](https://github.com/NousResearch/hermes-agent/releases) | 12-17 07:22 | 預發布；外掛可呼叫 Nous Portal、Bot Chat 標題修正、CodeQL 相關日誌防護 |
| [canary.20261216T232433Z-v1.0.6](https://github.com/NousResearch/hermes-agent/releases) | 12-17 00:03 | 預發布；GPT-6.3 Astra Persistent、`hermes machines` |
| **[v1.0.6](https://github.com/NousResearch/hermes-agent/releases)** | 12-16 23:03 | **目前最新穩定版** |
| [v1.0.5](https://github.com/NousResearch/hermes-agent/releases) | 12-16 13:28 | 358 個已合併 PR；具名 SSH 機器、Codex 額度重置時間 |

註：頁面時間未標年份與時區，以官方頁面為準。

---

## 4. 社群討論與已知問題

過去 24 小時未查到可靠的第三方討論。本次執行環境無法讀取 GitHub issues，故不列新增 issue，以免誤報；最新狀態請見 [Issues](https://github.com/NousResearch/hermes-agent/issues?q=is%3Aissue+sort%3Acreated-desc)。

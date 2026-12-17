# Hermes-Agent 每日情報 — 2026-12-17

> 資料來源涵蓋截至 2026-12-17 UTC 過去 24 小時內可查詢到的最新公開資訊。

---

## 1. 今日重點摘要

1. **目前穩定版為 v1.0.6（12-16 23:03 發布，標示 Latest）。** 修正 Hermes Cloud 上行動裝置推播配對後可能持續斷線的問題，並新增 Desktop 當機復原提示、縮小行內圖片、讓 gateway 逾時訊息更清楚。（[releases](https://github.com/NousResearch/hermes-agent/releases)）

2. **v1.0.5（12-16 13:28）整合 358 個已合併 PR。** 新增具名 SSH 機器與 `hermes machines` 指令、Desktop 保持最新回覆在視野內、外掛可讓技能編輯不納入背景審查，另有 Codex 額度重置時間顯示與新的外掛目錄項目。（[releases](https://github.com/NousResearch/hermes-agent/releases)）

3. **新預發布版 canary.20261216T232433Z-v1.0.6（12-17 00:03）。** 在模型選擇器與推理控制加入 GPT-6.3 Astra Persistent 模式，並修正 webapp 側欄「New chat」；macOS arm64、Windows arm64/x64 煙霧測試皆通過。（[releases](https://github.com/NousResearch/hermes-agent/releases)）

---

## 2. LLM 串接實戰回報

過去 24 小時未查到第三方的 Claude／Gemini／本地模型實戰回報，不予編寫。

- **GPT**：canary 版加入 GPT-6.3 Astra Persistent 模式選項（預發布，見 [releases](https://github.com/NousResearch/hermes-agent/releases)）。
- **Codex**：v1.0.5 新增 Codex 額度重置時間顯示（見 [releases](https://github.com/NousResearch/hermes-agent/releases)）。

---

## 3. 版本與 release 動態

| 版本 | 時間（依頁面顯示，未標註時區） | 說明 |
|------|----------|------|
| [canary.20261216T232433Z-v1.0.6](https://github.com/NousResearch/hermes-agent/releases) | 12-17 00:03 | 預發布；GPT-6.3 Astra Persistent、具名 SSH 機器、webapp 側欄修正 |
| **[v1.0.6](https://github.com/NousResearch/hermes-agent/releases)** | 12-16 23:03 | **目前最新穩定版**；行動推播修正、Desktop 當機復原提示、gateway 逾時訊息 |
| [v1.0.5](https://github.com/NousResearch/hermes-agent/releases) | 12-16 13:28 | 358 個已合併 PR；`hermes machines`、Codex 額度重置時間、外掛目錄 |
| [canary.20261216T064443Z-v1.0.4](https://github.com/NousResearch/hermes-agent/releases) | 12-16 07:25 | 預發布；頁面僅列下載與煙霧測試（全數通過） |

註：頁面時間未標年份與時區，以官方頁面為準。

---

## 4. 社群討論與已知問題

過去 24 小時未查到可靠的第三方討論。本次執行環境無法讀取 GitHub issues，故不列新增 issue，以免誤報；最新狀態請見 [Issues](https://github.com/NousResearch/hermes-agent/issues?q=is%3Aissue+sort%3Acreated-desc)。

# Hermes-Agent 每日情報 — 2026-12-19

> 資料來源涵蓋截至 2026-12-19 UTC 過去 24 小時內可查詢到的最新公開資訊。

---

## 1. 今日重點摘要

1. **新穩定版 v1.0.7 已發布，目前標示為 Latest。** 這是涵蓋 148 個已合併 PR 的 patch 版本，範圍包括 Desktop、Microsoft Store、CLI、Docker 與 Hermes Cloud；官方表示完整的整理版說明將延到 v1.1.0。頁面顯示發布時間為 12-18 07:05，未標註時區。（[v1.0.7](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.7)）

2. **新預發布版 canary.20261218T064609Z-v1.0.6（12-18 07:22 UTC）。** 內容有 prompt 建議的快取寫入修正、Hosted Artifacts 讀取內容改視為不受信任的工具輸出、`/restart` 在 Windows Store 更新後仍可運作，以及多項 Desktop／TUI 修正。（[canary release](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261218T064609Z-v1.0.6)）

---

## 2. LLM 串接實戰回報

過去 24 小時未查到第三方的 Claude／GPT／Gemini 實戰回報，不予編寫。官方 release 說明中與模型相關的項目如下：

- **本地模型**：v1.0.7 將 Inkling 2 Mini 列為 16 GB GPU 與 32 GB RTX Spark 的本地執行選項（[v1.0.7](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.7)）。canary 另修正本地模型的快取指示器行為，使其隨閒置卸載而變化（[canary](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261218T064609Z-v1.0.6)）。
- **自訂端點**：canary 中 Desktop 新增「+ New endpoint」操作，且自訂端點的編輯模式與 Provider ID 脫鉤；已設定的 Authorization 標頭現在不分大小寫，一律取代 SDK 的 bearer token（[canary](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261218T064609Z-v1.0.6)）。
- 兩份說明都未提及 Claude、GPT、Gemini 等特定託管模型的變動。

---

## 3. 版本與 release 動態

| 版本 | 時間（頁面顯示） | 說明 |
|------|----------|------|
| [canary.20261218T064609Z-v1.0.6](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261218T064609Z-v1.0.6) | 12-18 07:22 UTC | 預發布；涵蓋 main 上 853 個 commit；安全強化（Hosted Artifacts、A2A 卡片綁定對端來源、網站政策黑名單跨 profile 套用） |
| **[v1.0.7](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.7)** | 12-18 07:05（未標時區） | **目前最新穩定版**；148 個 PR、398 個非合併 commit、32 個已關閉 issue；無列出 breaking changes |
| [canary.20261217T064500Z-v1.0.6](https://github.com/NousResearch/hermes-agent/releases) | 12-17 07:22 | 預發布；外掛可呼叫 Nous Portal |
| [v1.0.6](https://github.com/NousResearch/hermes-agent/releases) | 12-16 23:03 | 前一代穩定版 |

**v1.0.7 重點**（皆摘自官方說明，細節未逐項列出）：Desktop 輸入框的下一則提示建議以淡色文字顯示（可關閉）、開啟聊天與切換 session 更快；Portal 聊天分頁新增即時狀態標記；外掛可透過具憑證的 provider 請求呼叫 Nous Portal。

**升級方式**：CLI 執行 `hermes update` 或重跑安裝指令；Docker／Hermes Cloud 拉取 `nousresearch/hermes-agent:stable`（或 `:latest`）後重建容器；Desktop 使用內建更新或下載新版；Microsoft Store 版透過 Store 更新。（[v1.0.7](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.7)）

註：頁面時間未標年份與時區，v1.0.7 說明內文的發布日期寫為 2026-12-17，與頁面顯示的 12-18 有出入，以官方頁面為準。

---

## 4. 社群討論與已知問題

過去 24 小時未查到可靠的第三方討論。本次執行環境無法讀取 GitHub issues，故不列新增 issue，以免誤報；最新狀態請見 [Issues](https://github.com/NousResearch/hermes-agent/issues?q=is%3Aissue+sort%3Acreated-desc)。

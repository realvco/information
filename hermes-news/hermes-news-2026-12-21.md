# Hermes-Agent 每日情報 — 2026-12-21

> 資料來源涵蓋截至 2026-12-21 UTC 過去 24 小時內可查詢到的最新公開資訊。

---

## 1. 今日重點摘要

1. **新穩定版 v1.0.8 發布（標示 Latest）。** 這是涵蓋 416 個已合併 PR 的 patch 版本（v1.0.7 為 148 個），頁面顯示 12-20 08:07 發布（未標時區；內文日期寫 12-19）。重點：跨 agent 共用專案、可將 agent 複製到 Cloud 機器、排程工作可錯開啟動時間、webhook 可佇列不同事件、shell hook 可喚醒閒置 session，另有 CLI 串流、session 搜尋與壓縮對話恢復的效能提升。（[v1.0.8](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.8)）

2. **v1.0.8 發布時有 5 個 Linux Desktop E2E 測試分片失敗，維護者於發布時自動豁免。** 分片為 10 個中的第 1、3、6、9、10 號；追求穩定的使用者可留意後續 patch。（[v1.0.8](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.8)）

3. **完整整理版說明仍延到 v1.1.0。** v1.0.8 頁面未列出安全修正或破壞性變更。（[v1.0.8](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.8)）

---

## 2. LLM 串接實戰回報

過去 24 小時未查到第三方的實戰回報，不予編寫。v1.0.8 的 release 說明未列出任何 provider／模型相關變動（Claude、GPT、Gemini、本地模型皆無）。（[v1.0.8](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.8)）

上一個 canary（12-19）曾將 Gemini Helium 加入 OpenRouter 精選清單並支援其最低思考下限。（[canary.20261219T064340Z-v1.0.7](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261219T064340Z-v1.0.7)）

---

## 3. 版本與 release 動態

| 版本 | 時間（頁面顯示，未標時區） | 說明 |
|------|----------|------|
| **[v1.0.8](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.8)** | 12-20 08:07 | **目前最新穩定版**；416 個 PR、154 個已關閉 issue |
| [canary.20261220T080916Z-v1.0.8](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261220T080916Z-v1.0.8) | 12-20 08:46 | 預發布；macOS arm64、Windows arm64／x64 冒煙測試通過 |
| [canary.20261220T064359Z-v1.0.7](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261220T064359Z-v1.0.7) | 12-20 07:23 | 預發布；內容以社群貢獻的外掛目錄新增為主 |
| [v1.0.7](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.7) | 12-18 07:05 | 前一個穩定版 |

**升級方式**：CLI 執行 `hermes update` 或重跑安裝程式；Docker／Hermes Cloud 拉取 `nousresearch/hermes-agent:stable`（或 `:latest`）後重建容器；Desktop 使用內建更新、Release 頁下載或 Microsoft Store。（[v1.0.8](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.8)）

---

## 4. 社群討論與已知問題

以下為 issues 清單最新幾筆（皆為單一回報，僅列標題，不代表已確認的普遍問題）：

- [#173887](https://github.com/NousResearch/hermes-agent/issues/173887)：Desktop 1.0.8 在 macOS 重新安裝後，外掛安裝程式出現 import 錯誤（P2 bug）。
- [#173874](https://github.com/NousResearch/hermes-agent/issues/173874)：agent 對執行中的 Chrome profile 直接寫入原始 SQLite，造成資料遺失（P2 bug）。
- [#173868](https://github.com/NousResearch/hermes-agent/issues/173868)：Windows 上 Desktop 因 Electron 主程序同步 I/O 導致 UI 卡頓（P2 bug）。
- [#173878](https://github.com/NousResearch/hermes-agent/issues/173878)：每次 API 呼叫都重新複製並清理歷史訊息（P2 效能）。
- [#173872](https://github.com/NousResearch/hermes-agent/issues/173872)：Group Chat 主機層級 16 MiB 事件額度會無聲耗盡且未見文件說明（P2 bug）。

未查到可靠的第三方社群討論。完整清單見 [Issues](https://github.com/NousResearch/hermes-agent/issues?q=is%3Aissue+sort%3Acreated-desc)。

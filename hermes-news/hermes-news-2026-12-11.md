# Hermes-Agent 每日情報 — 2026-12-11

> 資料來源涵蓋截至 2026-12-11 UTC 過去 24 小時內可查詢到的最新公開資訊。

---

## 1. 今日重點摘要

1. **Hermes-Agent 發布穩定版 v1.0.1（patch release），目前最新穩定版。** 依 releases 頁面所示（未標註時區）為 12-11 00:41，彙整 v1.0.0 之後約 311 個已合併 PR、1,481 個 commit、179 個已關閉 issue；完整的整理版 release notes 預告留待 v1.1.0。（[v1.0.1](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.1)）

2. **MCP 管理與更新通道有明顯調整。** 純 MCP 安裝現在在 Desktop、TUI 與傳統 CLI 都有統一的狀態、停用、移除控制；Webapp 與遠端主機新增 Stable／Canary／Main 更新通道選擇，Desktop 原始碼安裝可原地遷移至 Stable bundle。（[v1.0.1](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.1)）

3. **安全性：文件站更新 dompurify，處理 GHSA-hrxw-jjj6-2g2j。** 影響範圍為文件站（docs app）。（[v1.0.1](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.1)）

---

## 2. LLM 串接實戰回報

過去 24 小時未查到第三方的 Claude／GPT／Gemini 實戰回報。release 頁面可見的模型相關項目如下（皆為官方 release 說明，非使用回報）：

- **GPT／ChatGPT：** Connections 頁面新增 ChatGPT；另有統一的 Settings › Models 頁面與 agent 選擇器。（[v1.0.1](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.1)）
- **本地模型：** llama.cpp 引擎改為按需安裝，不再隨 Desktop bundle 附帶，使用本地模型的人升級後需留意。（[v1.0.1](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.1)）
- **Claude／Gemini：** release 說明頁未提及。

---

## 3. 版本與 release 動態

| 版本 | 時間（依頁面顯示，未標註時區） | 說明 |
|------|----------|------|
| **[v1.0.1](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.1)** | 12-11 00:41 | **目前最新穩定版**；MCP 控制、更新通道、Desktop 遷移、側邊欄改版、新增 `gateway.api_port` 設定、外掛安裝加入權限同意檢視 |
| [canary.20261210T065530Z-v1.0.0](https://github.com/NousResearch/hermes-agent/releases) | 12-10 07:49 | 預發布版；Stable/Canary/Main 通道選擇、外掛安裝同意檢查、更新與 gateway service 修正 |
| [canary.20261210T022429Z-v1.0.0](https://github.com/NousResearch/hermes-agent/releases) | 12-10 03:21 | 預發布版；Desktop 品質調整、側邊欄效能修正、Teams webhook 強化、Mattermost、語音 API key、HEIC 圖片貼上修正 |
| [v1.0.0「The Olympus Release」](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.0) | 12-08 12:23 | 前一個穩定版 |

註：releases 頁面全文過長，僅讀取前段；Desktop 安裝檔（.exe/.dmg）在 v1.0.1 無變動，將隨下一次 bundle 更新。

---

## 4. 社群討論與已知問題

v1.0.1 release 頁面未列出已知問題。過去 24 小時未查到可靠的第三方討論；網路搜尋結果多為舊版本資料，不予採用。本次執行環境無法讀取 GitHub issues，故不列新增 issue，以免誤報。最新狀態請見 [Issues](https://github.com/NousResearch/hermes-agent/issues?q=is%3Aissue+sort%3Acreated-desc)。

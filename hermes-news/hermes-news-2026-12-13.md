# Hermes-Agent 每日情報 — 2026-12-13

> 資料來源涵蓋截至 2026-12-13 UTC 過去 24 小時內可查詢到的最新公開資訊。

---

## 1. 今日重點摘要

1. **Hermes-Agent 發布穩定版 v1.0.3（patch release），為目前標示 Latest 的穩定版。** releases 頁面顯示為 12-12 20:35（未標註時區）；彙整約 372 個已合併 PR，涵蓋桌面版、Store app、CLI 與 Docker，並附上從 v1.0.0–v1.0.2 更新 Windows Store 版（gateway 執行中）的暫行解法。（[v1.0.3](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.3)）

2. **canary 版新增 Gemini Transcribe 1 作為語音轉文字（STT）提供者。** 預發布版 canary.20261212T203744Z-v1.0.3 另讓 `/compress` 可重用已備妥的摘要，並含語音、側邊欄與外掛更新修正；屬預發布，尚未進入穩定版。（[releases](https://github.com/NousResearch/hermes-agent/releases)）

3. **更早的 canary 帶來外掛目錄擴充與用量政策。** canary.20261212T065149Z-v1.0.2 加入大量外掛目錄項目、provider profile 的宣告式帳號用量政策，並阻擋 Store 安裝版的自動 Windows 搬移。（[releases](https://github.com/NousResearch/hermes-agent/releases)）

---

## 2. LLM 串接實戰回報

過去 24 小時未查到第三方的 Claude／GPT／Gemini／本地模型實戰回報，不予編寫。唯一相關的官方動態是上述 canary 加入 Gemini Transcribe 1 作為 STT 提供者（尚為預發布）。

---

## 3. 版本與 release 動態

| 版本 | 時間（依頁面顯示，未標註時區） | 說明 |
|------|----------|------|
| [canary.20261212T203744Z-v1.0.3](https://github.com/NousResearch/hermes-agent/releases) | 12-12 21:13 | 預發布版；Gemini Transcribe 1 STT、`/compress` 重用摘要、語音／側邊欄／外掛更新修正 |
| **[v1.0.3](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.3)** | 12-12 20:35 | **目前最新穩定版**；約 372 個已合併 PR；Windows Store 更新暫行解法 |
| [canary.20261212T065149Z-v1.0.2](https://github.com/NousResearch/hermes-agent/releases) | 12-12 07:26 | 預發布版；外掛目錄擴充、宣告式帳號用量政策 |
| [v1.0.2](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.2) | 12-11 08:05 | 前一個穩定版；補齊三平台桌面版建置 |
| [v1.0.1](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.1) | 12-11 00:41 | 約 311 個已合併 PR；桌面版未更新 |

註：releases 頁面全文過長，僅讀取前段；頁面時間未標年份與時區，以官方頁面為準。

---

## 4. 社群討論與已知問題

過去 24 小時未查到可靠的第三方討論；網路搜尋結果多為聚合或過時內容，不予採用。已知事項僅有 v1.0.3 說明中提到的 Windows Store 版更新問題（自 v1.0.0–v1.0.2 更新且 gateway 執行中時需用暫行解法）。本次執行環境無法讀取 GitHub issues，故不列新增 issue，以免誤報。最新狀態請見 [Issues](https://github.com/NousResearch/hermes-agent/issues?q=is%3Aissue+sort%3Acreated-desc)。

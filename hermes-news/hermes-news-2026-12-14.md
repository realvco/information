# Hermes-Agent 每日情報 — 2026-12-14

> 資料來源涵蓋截至 2026-12-14 UTC 過去 24 小時內可查詢到的最新公開資訊。

---

## 1. 今日重點摘要

1. **過去 24 小時無重大更新，目前穩定版仍為 v1.0.3。** v1.0.3 於 12-12 20:35（頁面顯示，未標註時區）發布，仍標示 Latest；完整說明延後到 v1.1.0。（[v1.0.3](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.3)）

2. **新增一個預發布 canary：canary.20261213T065224Z-v1.0.3。** 內容為桌面版 About 頁改由共用 hook 讀取機器名稱、語音交接修正（含 Gemini Live 朗讀完整回答）、Windows 登入指令將路徑以 PowerShell 字面值引用，以及外掛自動更新修正；屬預發布，尚未進入穩定版。（[releases](https://github.com/NousResearch/hermes-agent/releases)）

---

## 2. LLM 串接實戰回報

過去 24 小時未查到第三方的 Claude／GPT／Gemini／本地模型實戰回報，不予編寫。唯一相關的官方動態是上述 canary 修正 Gemini Live 語音交接時只讀部分答案的問題（預發布）。

---

## 3. 版本與 release 動態

| 版本 | 時間（依頁面顯示，未標註時區） | 說明 |
|------|----------|------|
| [canary.20261213T065224Z-v1.0.3](https://github.com/NousResearch/hermes-agent/releases) | 12-13 07:29 | 預發布版；桌面版 About、語音交接、Windows 登入路徑與外掛自動更新修正 |
| **[v1.0.3](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.3)** | 12-12 20:35 | **目前最新穩定版**；約 372 個已合併 PR；Windows Store 版自 v1.0.0–v1.0.2 更新前需先結束 gateway 程序 |
| [canary.20261212T203744Z-v1.0.3](https://github.com/NousResearch/hermes-agent/releases) | 12-12 21:13 | 預發布版；Gemini Transcribe 1 STT、`/compress` 重用摘要 |
| [v1.0.2](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.2) | 12-11 08:05 | 前一個穩定版；三平台桌面版建置 |

註：releases 頁面全文過長，僅讀取前段；頁面時間未標年份與時區，以官方頁面為準。

---

## 4. 社群討論與已知問題

過去 24 小時未查到可靠的第三方討論。已知事項僅有 v1.0.3 說明中提到的 Windows Store 版更新問題（自 v1.0.0–v1.0.2 更新時需先結束 gateway 程序）。本次執行環境無法讀取 GitHub issues，故不列新增 issue，以免誤報。最新狀態請見 [Issues](https://github.com/NousResearch/hermes-agent/issues?q=is%3Aissue+sort%3Acreated-desc)。

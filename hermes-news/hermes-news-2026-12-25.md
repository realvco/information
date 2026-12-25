# Hermes-Agent 每日情報 — 2026-12-25

> 資料來源涵蓋截至 2026-12-25 UTC 過去 24 小時內可查詢到的最新公開資訊。

---

## 1. 今日重點摘要

1. **新穩定版 v1.1.1 於 12-24 20:49（頁面顯示，未標時區）發布，目前穩定版為 v1.1.1。** 屬修補版本，修正行動 App 對 v1.1.0 gateway 的登入問題，使用者需將 gateway 更新至 v1.1.1；彙整自 v1.1.0 以來合併的 45 個 PR，完整說明延後到 v1.2.0。（[v1.1.1](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.1)）

2. **v1.1.1 的 canary 預發布已出現新功能：** 影音內容可跨輪保留、桌面版群組聊天依機器篩選、真實設定檔瀏覽時可選瀏覽器與 profile，另有桌面版與委派（fan-out）的錯誤修正。（[canary.20261224T205128Z-v1.1.1](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261224T205128Z-v1.1.1)）

---

## 2. LLM 串接實戰回報

過去 24 小時未查到第三方的 Claude／GPT／Gemini／本地模型實戰回報，不予編寫。

---

## 3. 版本與 release 動態

| 版本 | 時間（頁面顯示，未標時區） | 說明 |
|------|----------|------|
| **[v1.1.1](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.1)** | 12-24 20:49 | **目前最新穩定版**；修補行動 App 登入 |
| [canary.20261224T205128Z-v1.1.1](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261224T205128Z-v1.1.1) | 12-24 21:26 | 預發布；macOS arm64、Windows arm64／x64 冒煙測試通過 |
| [canary.20261224T064601Z-v1.1.0](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261224T064601Z-v1.1.0) | 12-24 07:22 | 預發布；compaction、套件中繼資料掃描、桌面版對話紀錄讀取的改善與修正 |
| [v1.1.0 The Marquee Release](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.0) | 12-23 20:36 | 前一穩定版（詳見[昨日情報](hermes-news-2026-12-24.md)） |

完整清單見 [Releases](https://github.com/NousResearch/hermes-agent/releases)。

---

## 4. 社群討論與已知問題

以下為 issues 清單最新幾筆，皆為單一回報，僅列標題，不代表已確認的普遍問題：

- [#176120](https://github.com/NousResearch/hermes-agent/issues/176120)：桌面版在新視窗開新對話時，會送出過期的手動模型選擇（P2 bug）。
- [#176104](https://github.com/NousResearch/hermes-agent/issues/176104)：`/home` 為符號連結時，Linux AppImage 更新後 gateway 仍陷入 203/EXEC 迴圈（P2 bug）。
- [#176125](https://github.com/NousResearch/hermes-agent/issues/176125)：桌面版語音聊天中說「don't」可能被當成回答 clarify 卡片（P3 bug）。
- [#176108](https://github.com/NousResearch/hermes-agent/issues/176108)：HeartBeat 2.0 的 Own Time 會在 Bot Chat 暴露完整內部喚醒提示（P3 bug）。
- 功能提議：[#176116](https://github.com/NousResearch/hermes-agent/issues/176116)（clarify 問題可附檔案）、[#176109](https://github.com/NousResearch/hermes-agent/issues/176109)（由 agent 建立 Projects）、[#176088](https://github.com/NousResearch/hermes-agent/issues/176088)（將 Computer use bridge 與 Electron app 分離）。

未查到可靠的第三方社群討論。完整清單見 [Issues](https://github.com/NousResearch/hermes-agent/issues?q=is%3Aissue+sort%3Acreated-desc)。

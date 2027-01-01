# Hermes-Agent 每日情報 — 2027-01-01

> 資料來源涵蓋截至 2027-01-01 UTC 過去 24 小時內可查詢到的最新公開資訊。

---

## 1. 今日重點摘要

1. **過去 24 小時無重大更新，目前最新穩定版仍為 v1.1.2。** 該版彙整 v1.1.1 以來 343 個已合併 PR（頁面顯示 12-28 02:40，未標時區）。（[v1.1.2](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.2)）

2. **新增一個預發布 canary：** `canary.20261231T064742Z-v1.1.2`（頁面顯示 12-31 07:29），新增從短對話儲存記憶、可搜尋 Library 文字檔、內建瀏覽器支援登入彈出視窗；修正記憶儲存的邊界情況，以及 Telegram 把 Ogg 音訊當成檔案傳送的問題。（[canary 說明](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261231T064742Z-v1.1.2)）

---

## 2. LLM 串接實戰回報

過去 24 小時未查到第三方的 Claude／GPT／Gemini／本地模型實戰回報，不予編寫。

---

## 3. 版本與 release 動態

| 版本 | 時間（頁面顯示，未標時區） | 說明 |
|------|----------|------|
| [canary.20261231T064742Z-v1.1.2](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261231T064742Z-v1.1.2) | 12-31 07:29 | 預發布；短對話記憶儲存、Library 文字檔搜尋、內建瀏覽器登入彈窗 |
| [canary.20261230T064714Z-v1.1.2](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261230T064714Z-v1.1.2) | 12-30 07:24 | 預發布；桌面專案選擇器、Matrix E2EE 後端選項 |
| **[v1.1.2](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.2)** | 12-28 02:40 | **目前最新穩定版**；已知問題：在獨立瀏覽器視窗開啟的聊天，會連回提供該頁面的 Hermes 實例 |

完整清單見 [Releases](https://github.com/NousResearch/hermes-agent/releases)。

---

## 4. 社群討論與已知問題

以下為 issues 清單 01-01 最新幾筆，皆為單一回報，僅列標題，不代表已確認的普遍問題（來源：[Issues](https://github.com/NousResearch/hermes-agent/issues)）：

- [#181243](https://github.com/NousResearch/hermes-agent/issues/181243)：桌面版取消次要重新撥接時，狀態可能在沒有開啟 socket 的情況下由離線變成已連線。
- [#181242](https://github.com/NousResearch/hermes-agent/issues/181242)：桌面版在新選取的 gateway 上重新連線時，會併入前一條路由尚未完成的重連。
- [#181223](https://github.com/NousResearch/hermes-agent/issues/181223)：MCP OAuth 的 client 狀態錯配，導致 refresh 時 `invalid_client`，之後反覆重新註冊並被永久擱置於背景。
- [#181208](https://github.com/NousResearch/hermes-agent/issues/181208)：`_SlashWorker.close` 在 leader 結束後，若子行程繼承管線，會卡在 `stream.close`。
- [#181206](https://github.com/NousResearch/hermes-agent/issues/181206)：CLI `/voice off` 之後可能又開始新的錄音並送出轉錄（連續模式重啟的競態）。
- 功能請求／提案：[#181225](https://github.com/NousResearch/hermes-agent/issues/181225)（背景摘要超過 10 秒回合保留期時維持顯示狀態）、[#181221](https://github.com/NousResearch/hermes-agent/issues/181221)（`/loop` 增強提案）。

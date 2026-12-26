# Hermes-Agent 每日情報 — 2026-12-26

> 資料來源涵蓋截至 2026-12-26 UTC 過去 24 小時內可查詢到的最新公開資訊。

---

## 1. 今日重點摘要

1. **過去 24 小時無新的穩定版，目前穩定版仍為 v1.1.1。** v1.1.1 於 12-24 20:49（頁面顯示，未標時區）發布，為修補行動 App 登入問題的版本，完整說明延後到 v1.2.0。（[v1.1.1](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.1)）

2. **新增一個 v1.1.1 的 canary 預發布：** 內容為桌面版主題與色盤修正、gateway 擷取修正、AppImage 更新修正，以及長對話的對話紀錄讀取加速。（[canary.20261225T064627Z-v1.1.1](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261225T064627Z-v1.1.1)）

---

## 2. LLM 串接實戰回報

過去 24 小時未查到第三方的 Claude／GPT／Gemini／本地模型實戰回報，不予編寫。

---

## 3. 版本與 release 動態

| 版本 | 時間（頁面顯示，未標時區） | 說明 |
|------|----------|------|
| [canary.20261225T064627Z-v1.1.1](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261225T064627Z-v1.1.1) | 12-25 07:36 | 預發布；桌面版主題／色盤、gateway 擷取、AppImage 更新修正，長對話紀錄讀取加速 |
| **[v1.1.1](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.1)** | 12-24 20:49 | **目前最新穩定版**；修補行動 App 登入 |

完整清單見 [Releases](https://github.com/NousResearch/hermes-agent/releases)。

---

## 4. 社群討論與已知問題

以下為 issues 清單最新幾筆，皆為單一回報，僅列標題，不代表已確認的普遍問題：

- [#176614](https://github.com/NousResearch/hermes-agent/issues/176614)：prompt.cancel 發生在佇列讀取期間時，排隊中的訊息會卡住直到重啟（P2 bug）。
- [#176611](https://github.com/NousResearch/hermes-agent/issues/176611)、[#176608](https://github.com/NousResearch/hermes-agent/issues/176608)：doctor 缺少「卡死 session」檢查；Web UI 看不到排隊訊息或卡住的回合，也無法清除（P2 bug）。
- [#176582](https://github.com/NousResearch/hermes-agent/issues/176582)：Windows 商店版更新在套件已暫存後仍停在「Downloading」（P2 bug）。
- [#176571](https://github.com/NousResearch/hermes-agent/issues/176571)：桌面版多次壓縮後對話紀錄遺失已儲存的訊息（P2 bug）。
- [#176567](https://github.com/NousResearch/hermes-agent/issues/176567)：行動連接器外掛主機啟動失敗，HTTP 502（P2 bug）。
- [#176602](https://github.com/NousResearch/hermes-agent/issues/176602)：磁碟清理的空目錄掃除會刪到 Hermes 執行期目錄（P3 bug）。

未查到可靠的第三方社群討論。完整清單見 [Issues](https://github.com/NousResearch/hermes-agent/issues?q=is%3Aissue+sort%3Acreated-desc)。

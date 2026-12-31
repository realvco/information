# Hermes-Agent 每日情報 — 2026-12-31

> 資料來源涵蓋截至 2026-12-31 UTC 過去 24 小時內可查詢到的最新公開資訊。

---

## 1. 今日重點摘要

1. **過去 24 小時無重大更新，目前最新穩定版仍為 v1.1.2。** 該版彙整 v1.1.1 以來 343 個已合併 PR（頁面顯示 12-28 02:40，未標時區）。（[v1.1.2](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.2)）

2. **新增一個預發布 canary：** `canary.20261230T064714Z-v1.1.2`（頁面顯示 12-30 07:24），桌面版新聊天輸入區加入專案選擇器、GPT 模型多檔案作業更快，並新增 Matrix E2EE 後端選項；另有數項 subagent 與桌面版修正，smoke test 通過。（[canary 說明](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261230T064714Z-v1.1.2)）

---

## 2. LLM 串接實戰回報

過去 24 小時未查到第三方的 Claude／Gemini／本地模型實戰回報，不予編寫。

### GPT（OpenAI）
- 上述 canary 提到「GPT 模型多檔案作業更快」，屬預發布版變更，尚未進入穩定版。（[canary 說明](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261230T064714Z-v1.1.2)）

---

## 3. 版本與 release 動態

| 版本 | 時間（頁面顯示，未標時區） | 說明 |
|------|----------|------|
| [canary.20261230T064714Z-v1.1.2](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261230T064714Z-v1.1.2) | 12-30 07:24 | 預發布；桌面專案選擇器、GPT 多檔案作業加速、Matrix E2EE 後端選項 |
| [canary.20261229T064713Z-v1.1.2](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261229T064713Z-v1.1.2) | 12-29 07:44 | 預發布；Codex 單一 WebSocket、表格與段落換行修正、外掛目錄項目 |
| **[v1.1.2](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.2)** | 12-28 02:40 | **目前最新穩定版**；已知問題：在獨立瀏覽器視窗開啟的聊天，會連回提供該頁面的 Hermes 實例 |

完整清單見 [Releases](https://github.com/NousResearch/hermes-agent/releases)。

---

## 4. 社群討論與已知問題

以下為 issues 清單 12-31 最新幾筆，皆為單一回報，僅列標題，不代表已確認的普遍問題（來源：[Issues](https://github.com/NousResearch/hermes-agent/issues)）：

- [#180490](https://github.com/NousResearch/hermes-agent/issues/180490)：doctor 指令在正常的 Homebrew 安裝上，誤提示要重新安裝 launcher。
- [#180467](https://github.com/NousResearch/hermes-agent/issues/180467)：iOS 語音模式在長時間通話中，播放延遲持續增加。
- [#180463](https://github.com/NousResearch/hermes-agent/issues/180463)：行動 App 的 diff 增減行在兩種主題下都使用預設文字顏色。
- [#180450](https://github.com/NousResearch/hermes-agent/issues/180450)：Windows 上瀏覽器重新連接時未檢查 cookie 清除，已登出卻顯示「ready」。
- [#180445](https://github.com/NousResearch/hermes-agent/issues/180445)：遮蔽機制會誤蓋掉 Python header 程式碼中的驗證方式字樣，且壓縮後把壞掉的程式碼傳給模型。
- 功能請求：[#180476](https://github.com/NousResearch/hermes-agent/issues/180476)（桌面版一鍵回溯到先前對話回合並還原檔案）、[#180475](https://github.com/NousResearch/hermes-agent/issues/180475)（專案本地 Markdown 斜線指令）。

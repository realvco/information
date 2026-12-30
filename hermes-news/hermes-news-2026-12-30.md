# Hermes-Agent 每日情報 — 2026-12-30

> 資料來源涵蓋截至 2026-12-30 UTC 過去 24 小時內可查詢到的最新公開資訊。

---

## 1. 今日重點摘要

1. **過去 24 小時無重大更新，目前最新穩定版仍為 v1.1.2。** 該版為彙整 v1.1.1 以來 343 個已合併 PR 的修補版（頁面顯示 12-28 02:40，未標時區）。（[v1.1.2](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.2)）

2. **新增一個預發布 canary：** `canary.20261229T064713Z-v1.1.2`（頁面顯示 12-29 07:44），加入桌面版 subagent 控制，ChatGPT 登入的 Codex 請求改為共用單一 WebSocket，並修正 CLI、TUI 與聊天平台中表格和段落換行的問題；另有多筆外掛目錄項目。macOS／Windows 套件 smoke test 通過。（[canary 說明](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261229T064713Z-v1.1.2)）

---

## 2. LLM 串接實戰回報

過去 24 小時未查到第三方的 Claude／Gemini／本地模型實戰回報，不予編寫。

### GPT（OpenAI）
- 上述 canary 提到「ChatGPT 登入的 Codex 請求保持單一 WebSocket」，屬預發布版變更，尚未進入穩定版。（[canary 說明](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261229T064713Z-v1.1.2)）

---

## 3. 版本與 release 動態

| 版本 | 時間（頁面顯示，未標時區） | 說明 |
|------|----------|------|
| [canary.20261229T064713Z-v1.1.2](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261229T064713Z-v1.1.2) | 12-29 07:44 | 預發布；桌面 subagent 控制、Codex 單一 WebSocket、換行修正 |
| **[v1.1.2](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.2)** | 12-28 02:40 | **目前最新穩定版**；已知問題：從另一台機器開啟於獨立視窗的聊天，會連回提供該頁面的 Hermes 實例 |
| [canary.20261228T065539Z-v1.1.2](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261228T065539Z-v1.1.2) | 12-28 07:33 | 預發布；Studio Router 媒體後端、telegram-reactions 等外掛 |

完整清單見 [Releases](https://github.com/NousResearch/hermes-agent/releases)。

---

## 4. 社群討論與已知問題

以下為 issues 清單 12-30 最新幾筆，皆為單一回報，僅列標題，不代表已確認的普遍問題（來源：[Issues](https://github.com/NousResearch/hermes-agent/issues)）：

- [#179581](https://github.com/NousResearch/hermes-agent/issues/179581)：cron 輸出保留機制只清理 `*.md`，孤立的暫存檔不會被回收。
- [#179580](https://github.com/NousResearch/hermes-agent/issues/179580)：`.fire-*.lock` 檔案持續累積，刪除工作後也不會清除。
- [#179545](https://github.com/NousResearch/hermes-agent/issues/179545)：memory 工具批次 `patch` 操作失敗，出現 "content is required"。
- [#179547](https://github.com/NousResearch/hermes-agent/issues/179547)：`message_agent` 工具存在於 agent.tools，卻未出現在模型可呼叫的工具介面。
- [#179573](https://github.com/NousResearch/hermes-agent/issues/179573)：行動 App 無語音回覆路徑。
- [#179521](https://github.com/NousResearch/hermes-agent/issues/179521)：HERMES_HOME 位於不分大小寫磁碟（Mac 共享資料夾）時，Linux 安裝失敗。

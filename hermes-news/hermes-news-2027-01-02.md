# Hermes-Agent 每日情報 — 2027-01-02

> 資料來源涵蓋截至 2027-01-02 UTC 過去 24 小時內可查詢到的最新公開資訊。

---

## 1. 今日重點摘要

1. **新穩定版 v1.1.3 發布，標示為 Latest。** 頁面顯示 01-01 19:26（未標時區），彙整 v1.1.2 以來 1,691 個已合併 PR；亮點包括 Marketplace 分頁的現成 agent、預設啟用的裝置端語音轉文字（TinyASR）、以輸入文字建立 routine。（[v1.1.3](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.3)）

2. **v1.1.3 已知問題：** 同一個聊天在兩個視窗開啟時，從另一視窗送出的訊息可能暫時順序錯亂，或回覆顯示兩次；說明指出會自行校正、不會遺失資料，下一版修正。（同上）

3. **新增兩個 canary 預發布：** `canary.20270101T192859Z-v1.1.3`（01-01 20:05）與 `canary.20270101T064715Z-v1.1.2`（01-01 07:21），後者含原生 /mail 頁面與 CLI/TUI 信件介面。（見下方第 3 節表格）

---

## 2. LLM 串接實戰回報

過去 24 小時未查到第三方的 Claude／GPT／Gemini／本地模型實戰回報，不予編寫。

僅有一則與本地模型相關的 issue（單一回報）：[#181820](https://github.com/NousResearch/hermes-agent/issues/181820) 指出 `local_runtime` 在 macOS／Linux 統一記憶體主機上，llama-server 的 prompt cache 未設上限。

---

## 3. 版本與 release 動態

| 版本 | 時間（頁面顯示，未標時區） | 說明 |
|------|----------|------|
| **[v1.1.3](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.3)** | 01-01 19:26 | **目前最新穩定版**；1,691 個 PR；Marketplace、TinyASR、輸入文字建立 routine |
| [canary.20270101T192859Z-v1.1.3](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20270101T192859Z-v1.1.3) | 01-01 20:05 | 預發布；Marketplace agent 設定／更新卡片、Desktop 工具呼叫動態效果；macOS arm64、Windows arm64／x64 冒煙測試通過 |
| [canary.20270101T064715Z-v1.1.2](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20270101T064715Z-v1.1.2) | 01-01 07:21 | 預發布；原生 /mail 頁面、兩列動態工具執行軌跡、compaction 與模型路由 fallback 改進 |

完整清單見 [Releases](https://github.com/NousResearch/hermes-agent/releases)。

---

## 4. 社群討論與已知問題

以下為 issues 清單 01-02 最新幾筆，皆為單一回報，僅列標題，不代表已確認的普遍問題（來源：[Issues](https://github.com/NousResearch/hermes-agent/issues)）：

- [#181806](https://github.com/NousResearch/hermes-agent/issues/181806)：canary 20270101T064715Z 的 hermes-mail 控制端點在 portal.nousresearch.com 回 404。
- [#181789](https://github.com/NousResearch/hermes-agent/issues/181789)：MCP 請求使用 httpx 預設 User-Agent，部分託管伺服器回 403。
- [#181857](https://github.com/NousResearch/hermes-agent/issues/181857)：桌面版串接式語音聊天在麥克風收到喇叭聲時，會切斷自己的回覆。
- [#181854](https://github.com/NousResearch/hermes-agent/issues/181854)：桌面版使用者訊息在滑鼠移過時於兩行截斷與全文間閃爍。
- [#181850](https://github.com/NousResearch/hermes-agent/issues/181850)：封存正式 App 的 Bot Chat 會不可逆地移除其 Bot Chat 身分。
- [#181837](https://github.com/NousResearch/hermes-agent/issues/181837)：Kanban dispatch tick 未限定目前看板，claim 時 hook payload 帶錯看板。
- 功能請求：[#181856](https://github.com/NousResearch/hermes-agent/issues/181856)（首次設定時提供 SSH）、[#181784](https://github.com/NousResearch/hermes-agent/issues/181784)（`session_search.allow_cross_profile` 單向設定）。

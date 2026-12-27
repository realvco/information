# Hermes-Agent 每日情報 — 2026-12-27

> 資料來源涵蓋截至 2026-12-27 UTC 過去 24 小時內可查詢到的最新公開資訊。

---

## 1. 今日重點摘要

1. **目前穩定版仍為 v1.1.1，過去 24 小時無新的穩定版。** v1.1.1 於 12-24 20:49（頁面顯示，未標時區）發布，修補行動 App 登入問題，完整說明延後到 v1.2.0。（[v1.1.1](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.1)）

2. **新增一個 canary 預發布（12-26 21:33）：** 內容包含讓 agent 感知各台機器的硬體與用途、將 compaction 重構為較小模組並加入型別化觸發與防護，以及 gateway 重連重播、核准 diff 中的密鑰遮蔽、Kanban 配額處理等修正。（[canary.20261226T205946Z-v1.1.1](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261226T205946Z-v1.1.1)）

3. **12-26 早上的 canary 同樣值得留意：** 新增社群記憶目錄、session 搜尋調整、cron 排程，並移除委派花費上限與佇列式 fan-out。（[canary.20261226T064437Z-v1.1.1](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261226T064437Z-v1.1.1)）

---

## 2. LLM 串接實戰回報

過去 24 小時未查到第三方的 Claude／GPT／Gemini／本地模型實戰回報，不予編寫。

官方 issue 中與供應商相關的僅一筆單一回報：[#177037](https://github.com/NousResearch/hermes-agent/issues/177037)，auth health monitor 每 2 分鐘重送一次已被拒絕的 Codex refresh token（OpenAI 供應商，P2 bug）。

---

## 3. 版本與 release 動態

| 版本 | 時間（頁面顯示，未標時區） | 說明 |
|------|----------|------|
| [canary.20261226T205946Z-v1.1.1](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261226T205946Z-v1.1.1) | 12-26 21:33 | 預發布；agent 感知機器硬體／用途、compaction 模組化重構、gateway 重連重播與密鑰遮蔽等修正 |
| [canary.20261226T064437Z-v1.1.1](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261226T064437Z-v1.1.1) | 12-26 07:38 | 預發布；社群記憶目錄、cron 排程、GPT 模型修正，移除委派花費上限 |
| **[v1.1.1](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.1)** | 12-24 20:49 | **目前最新穩定版**；修補行動 App 登入 |

完整清單見 [Releases](https://github.com/NousResearch/hermes-agent/releases)。

---

## 4. 社群討論與已知問題

以下為 issues 清單最新幾筆，皆為單一回報，僅列標題，不代表已確認的普遍問題：

- [#177045](https://github.com/NousResearch/hermes-agent/issues/177045)：密鑰遮蔽機制會誤改 write_file／execute_code 寫入的原始碼中、名稱含密鑰關鍵字的賦值，導致磁碟上的檔案被破壞（P2 bug）。
- [#177009](https://github.com/NousResearch/hermes-agent/issues/177009)：公開基準測試發現 Hermes 輸出「長得像工具呼叫的文字」而未實際呼叫工具（P2 bug）。
- [#177044](https://github.com/NousResearch/hermes-agent/issues/177044)、[#177043](https://github.com/NousResearch/hermes-agent/issues/177043)：gateway 的投遞失敗分類器把 HTTP 503 視為未知；relay adapter 轉換送出結果時遺失 permanent 與 retry_after（P2 bug）。
- [#176992](https://github.com/NousResearch/hermes-agent/issues/176992)：本地對話關閉再開啟後，/context、/usage、/status 顯示的 context 偏小（P2 bug）。
- [#176993](https://github.com/NousResearch/hermes-agent/issues/176993)：桌面版切回對話後，進行中回合的步驟重複顯示（P2 bug）。
- [#177046](https://github.com/NousResearch/hermes-agent/issues/177046)：Android 新對話的「選擇工作區」缺少既有的無資料夾專案（P2 bug）。
- [#177007](https://github.com/NousResearch/hermes-agent/issues/177007)：功能需求——桌面版與 Web Dashboard 的 profile 支援資料夾／可收合群組（P3）。

未查到可靠的第三方社群討論。完整清單見 [Issues](https://github.com/NousResearch/hermes-agent/issues?q=is%3Aissue+sort%3Acreated-desc)。

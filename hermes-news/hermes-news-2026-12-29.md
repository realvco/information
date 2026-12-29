# Hermes-Agent 每日情報 — 2026-12-29

> 資料來源涵蓋截至 2026-12-29 UTC 過去 24 小時內可查詢到的最新公開資訊。

---

## 1. 今日重點摘要

1. **穩定版升級為 v1.1.2（頁面顯示 12-28 02:40，未標時區）。** 此為彙整 v1.1.1 以來 343 個已合併 PR 的修補版，涵蓋桌面 App、Microsoft Store App、CLI、Docker 與 Hermes Cloud；完整說明延後到 v1.2.0。（[v1.1.2](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.2)）

2. **v1.1.2 新增「重複任務排程提示」試驗：** 任務完成後可顯示卡片，詢問是否排程重複執行；僅限分享使用統計的新安裝，其中一半會看到，既有安裝與通訊軟體不受影響。（[v1.1.2](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.2)）

3. **v1.1.2 另有：** 檔案版本歷史（預覽、比較、還原）、跨機器群組聊天、Windows 主機的 SSH 已存機器、待處理記憶變更的檢視對話框、受保護檔案寫入的核准卡片 diff，以及 Nous 方案額度用盡時可選擇啟用的備援。（[v1.1.2](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.2)）

4. **已知問題：** 瀏覽器版中，從另一台機器開啟於獨立視窗的聊天，也會連回提供該頁面的 Hermes 實例（聊天仍可運作，修正預計於下一版，PR #177635）；發布時有 3 個 CI 測試失敗（Linux 桌面 E2E、兩個 Windows 安裝／更新 E2E），已自動豁免。（[v1.1.2](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.2)）

---

## 2. LLM 串接實戰回報

過去 24 小時未查到第三方的 Claude／GPT／Gemini／本地模型實戰回報，不予編寫。v1.1.2 發布說明亦未提及特定模型供應商的變更，僅有上述 Nous 方案額度備援選項。

---

## 3. 版本與 release 動態

| 版本 | 時間（頁面顯示，未標時區） | 說明 |
|------|----------|------|
| [canary.20261228T065539Z-v1.1.2](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261228T065539Z-v1.1.2) | 12-28 07:33 | 預發布；含 macOS／Windows 桌面版，新增多筆外掛目錄項目與 Compatify 外掛設定變更 |
| [canary.20261228T024322Z-v1.1.2](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261228T024322Z-v1.1.2) | 12-28 03:21 | 預發布；檔案版本歷史、Show in Explorer、跨機器群組聊天、Windows SSH、效能與記憶體修正 |
| **[v1.1.2](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.2)** | 12-28 02:40 | **目前最新穩定版**；343 個 PR 的修補版 |
| [canary.20261227T064431Z-v1.1.1](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261227T064431Z-v1.1.1) | 12-27 07:22 | 預發布；compaction 與工具結果處理、session 搜尋加速、MCP discovery 期間 gateway 停止的修正 |

截至查詢時未見 12-29 的新 release。完整清單見 [Releases](https://github.com/NousResearch/hermes-agent/releases)。

---

## 4. 社群討論與已知問題

以下為 issues 清單最新幾筆，皆為單一回報，僅列標題，不代表已確認的普遍問題：

- [#178641](https://github.com/NousResearch/hermes-agent/issues/178641)：自動啟動的 idle-exit gateway，在預設 profile 有 cron 工作時永不退出。
- [#178649](https://github.com/NousResearch/hermes-agent/issues/178649)：Web App 在 5 個以上分頁時顯示「Bot Chat」而非 profile 名稱，且可能遺失釘選分頁。
- [#178657](https://github.com/NousResearch/hermes-agent/issues/178657)：背景程序的 heartbeat 在行動 App 中顯示為訊息。
- [#178590](https://github.com/NousResearch/hermes-agent/issues/178590)：`managed_run_exit_code` 遇到 NULL payload 拋出 TypeError，中止 crash sweep（P2 bug）。
- [#178589](https://github.com/NousResearch/hermes-agent/issues/178589)：`list_recent_sessions_bounded` 遇到 model_config 損毀的 session 即中止（P2 bug）。
- [#178587](https://github.com/NousResearch/hermes-agent/issues/178587)：`prune_retired_tombstones` 遇到格式錯誤的 tombstone 列即中止交易（P2 bug）。
- [#178628](https://github.com/NousResearch/hermes-agent/issues/178628)：功能需求——為核准／clarify 卡片回應提供公開 SDK callback（P2）。
- [#178655](https://github.com/NousResearch/hermes-agent/issues/178655)：功能需求——CLI 捷徑列出近期 session 並顯示目前 session ID。

未查到可靠的第三方社群討論。完整清單見 [Issues](https://github.com/NousResearch/hermes-agent/issues?q=is%3Aissue+sort%3Acreated-desc)。

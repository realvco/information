# Hermes-Agent 每日情報 — 2026-12-28

> 資料來源涵蓋截至 2026-12-28 UTC 過去 24 小時內可查詢到的最新公開資訊。

---

## 1. 今日重點摘要

1. **目前穩定版仍為 v1.1.1，過去 24 小時無新的穩定版。** v1.1.1 於 12-24 20:49（頁面顯示，未標時區）發布，修補行動 App 登入問題，完整說明延後到 v1.2.0。（[v1.1.1](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.1)）

2. **新增一個 canary 預發布（12-27 07:22）：** 內容包含 compaction、web routes、inbox 查詢的改進，以及供應商顯示、profile 快取與模型授權的修正。（[canary.20261227T064431Z-v1.1.1](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261227T064431Z-v1.1.1)）

3. **Kanban worker／dispatcher 相關問題在 12-28 集中回報：** 多筆 issue 描述 worker 在 MCP discovery 逾時後提前結束、完成任務後不會終止、dispatcher 於同一輪重新排入並認領已當機的卡片（含多筆重複回報），皆為單一回報，尚未確認為普遍問題。（[#177671](https://github.com/NousResearch/hermes-agent/issues/177671)、[#177669](https://github.com/NousResearch/hermes-agent/issues/177669)、[#177670](https://github.com/NousResearch/hermes-agent/issues/177670)）

---

## 2. LLM 串接實戰回報

過去 24 小時未查到第三方的 Claude／GPT／Gemini／本地模型實戰回報，不予編寫。

官方 issue 中與供應商相關的僅一筆單一回報：[#177673](https://github.com/NousResearch/hermes-agent/issues/177673)，`doctor` 對 `moa` 供應商誤報缺少 API 金鑰，即使金鑰已設定。

---

## 3. 版本與 release 動態

| 版本 | 時間（頁面顯示，未標時區） | 說明 |
|------|----------|------|
| [canary.20261227T064431Z-v1.1.1](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261227T064431Z-v1.1.1) | 12-27 07:22 | 預發布；compaction、web routes、inbox 查詢改進，供應商顯示、profile 快取、模型授權修正 |
| [canary.20261226T205946Z-v1.1.1](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261226T205946Z-v1.1.1) | 12-26 21:33 | 預發布；機器硬體感知、compaction 分類器與防護、核准內容密鑰遮蔽 |
| [canary.20261226T064437Z-v1.1.1](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261226T064437Z-v1.1.1) | 12-26 07:38 | 預發布；session 搜尋調整、cron 排程、GPT 行為變更 |
| **[v1.1.1](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.1)** | 12-24 20:49 | **目前最新穩定版**；修補行動 App 登入 |

完整清單見 [Releases](https://github.com/NousResearch/hermes-agent/releases)。

---

## 4. 社群討論與已知問題

以下為 issues 清單最新幾筆，皆為單一回報，僅列標題，不代表已確認的普遍問題：

- [#177671](https://github.com/NousResearch/hermes-agent/issues/177671)：受管理的 Kanban worker 在 MCP discovery 逾時時，於第一個回合前就結束。
- [#177669](https://github.com/NousResearch/hermes-agent/issues/177669)：已完成任務的 Kanban worker 不會終止，watchdog 依賴 heartbeat 判斷存活。
- [#177670](https://github.com/NousResearch/hermes-agent/issues/177670)：dispatcher 在同一輪重新排入並再次認領已當機的卡片。
- [#177668](https://github.com/NousResearch/hermes-agent/issues/177668)：串流回覆的第二段被限流時，gateway 會重送回覆開頭（bug）。
- [#177636](https://github.com/NousResearch/hermes-agent/issues/177636)：Telegram 第二則快速訊息，在第一回合卡在 clarify 時持續排隊（P2 bug）。
- [#177650](https://github.com/NousResearch/hermes-agent/issues/177650)：Bot Chat 投遞每次都重讀所有已結算的回條（P2 效能）。
- [#177638](https://github.com/NousResearch/hermes-agent/issues/177638)：iOS 行動版，行內程式碼中的檔案路徑未出現在 agent 回覆中（P3 bug）。
- [#177656](https://github.com/NousResearch/hermes-agent/issues/177656)：功能需求——提供乾淨的 Hermes 程序列表（P3）。

另有多筆標為重複的 Kanban 回報（#177661–#177667）。未查到可靠的第三方社群討論。完整清單見 [Issues](https://github.com/NousResearch/hermes-agent/issues?q=is%3Aissue+sort%3Acreated-desc)。

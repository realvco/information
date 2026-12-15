# Hermes-Agent 每日情報 — 2026-12-15

> 資料來源涵蓋截至 2026-12-15 UTC 過去 24 小時內可查詢到的最新公開資訊。

---

## 1. 今日重點摘要

1. **新穩定版 v1.0.4 發布，目前為 Latest。** 頁面顯示 12-14 15:00 發布，整合自 v1.0.3 以來約 146 個已合併 PR，涵蓋桌面版、Microsoft Store 版、CLI、Docker 與 Hermes Cloud；Windows 使用者從 v1.0.3 更新後可能需手動重開應用程式。（[releases](https://github.com/NousResearch/hermes-agent/releases)）

2. **canary.20261214T150348Z-v1.0.4 預發布版加入 GPT-Live 語音。** 與 v1.0.4 為同一個 commit，Nous 登入後以 GPT-Live on Nous 作為預設即時語音選項，並新增 agentread 外掛、語音與桌面修正及設定檔遷移鎖；macOS 與兩種 Windows 架構的安裝冒煙測試通過。（[releases](https://github.com/NousResearch/hermes-agent/releases)）

3. **canary.20261214T070524Z-v1.0.3 帶來設定與穩定性改進。** 建立 CLI worktree 前先檢查磁碟空間、跨程序設定檔鎖（compare-and-set 寫入）、桌面版可登入 CLI 後端供應商，另有壓縮（compaction）調整與多項 gateway、SQLite 修正。（[releases](https://github.com/NousResearch/hermes-agent/releases)）

---

## 2. LLM 串接實戰回報

過去 24 小時未查到第三方的 Claude／GPT／Gemini／本地模型實戰回報，不予編寫。官方動態僅有：canary 版將 GPT-Live on Nous 設為 Nous 登入後的預設即時語音選項（預發布，見 [releases](https://github.com/NousResearch/hermes-agent/releases)）。

---

## 3. 版本與 release 動態

| 版本 | 時間（依頁面顯示，未標註時區） | 說明 |
|------|----------|------|
| **[v1.0.4](https://github.com/NousResearch/hermes-agent/releases)** | 12-14 15:00 | **目前最新穩定版**；約 146 個已合併 PR；Windows 自 v1.0.3 更新後可能需手動重開 |
| [canary.20261214T150348Z-v1.0.4](https://github.com/NousResearch/hermes-agent/releases) | 12-14 16:06 | 預發布；GPT-Live on Nous、agentread 外掛、設定檔遷移鎖 |
| [canary.20261214T070524Z-v1.0.3](https://github.com/NousResearch/hermes-agent/releases) | 12-14 07:49 | 預發布；worktree 磁碟檢查、設定檔鎖、compaction 調整 |
| [v1.0.3](https://github.com/NousResearch/hermes-agent/releases) | 12-12 20:35 | 前一個穩定版；Gemini Transcribe 1 STT、`/compress` 重用摘要 |

註：頁面時間未標年份與時區，以官方頁面為準；releases 頁面全文過長，僅讀取前段。

---

## 4. 社群討論與已知問題

過去 24 小時未查到可靠的第三方討論。已知事項：Windows 使用者從 v1.0.3 更新到 v1.0.4 後可能需手動重開應用程式（見 [releases](https://github.com/NousResearch/hermes-agent/releases)）。本次執行環境無法讀取 GitHub issues，故不列新增 issue，以免誤報；最新狀態請見 [Issues](https://github.com/NousResearch/hermes-agent/issues?q=is%3Aissue+sort%3Acreated-desc)。

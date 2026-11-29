# Hermes-Agent 每日情報 — 2026-11-29

> 資料來源涵蓋截至 2026-11-29 UTC 過去 24 小時內可查詢到的最新公開資訊。

---

## 1. 今日重點摘要

1. **v0.23.5 已升為穩定版**（2026-11-28 約 03:20 UTC），為彙整 v0.23.4 之後約 338 個已合併 PR 的 patch release；完整整理過的更新說明預計隨 v0.24.0 提供。（[releases feed](https://github.com/NousResearch/hermes-agent/releases.atom)）

2. **v0.23.6 的 release candidate 出現後又被標為廢棄**：`rc.1-v0.23.6`（約 08:31 UTC）之後，約 10:00 UTC 出現 `abandoned-rc.1-v0.23.6`，原因 feed 中未說明。（[releases feed](https://github.com/NousResearch/hermes-agent/releases.atom)）

3. **新增多則標為 security 的使用者回報**，涵蓋核准機制（approval gate）與寫入防護被繞過、Python `AIAgent` 忽略設定檔限制等（皆待維護者確認）。（見第 4 節）

---

## 2. LLM 串接實戰回報

### Claude／GPT／Gemini／本地模型

- 過去 24 小時新增 issue 中，未查到特定模型廠商（Claude／GPT／Gemini／本地模型）的串接實戰回報，不予編造。
- 與模型 API 串接相關：[#161280](https://github.com/NousResearch/hermes-agent/issues/161280) 回報 Responses 格式的 content parts 被送進 chat-completions 請求，導致 HTTP 400（P2 bug，發布日期為 11-28，可能略早於 24 小時窗口）。

---

## 3. 版本與 release 動態

| 版本 | 發布時間（UTC） | 說明 |
|------|----------|------|
| abandoned-rc.1-v0.23.6 | 2026-11-28 約 10:00 | v0.23.6 候選版被標為廢棄；feed 無說明 |
| rc.1-v0.23.6 | 2026-11-28 約 08:31 | v0.23.6 候選版；feed 無變更說明 |
| canary.20261128T064458Z-v0.23.5 | 2026-11-28 約 07:58 | 預先發行版；含桌面版下載（macOS Apple Silicon、Windows）與冒煙測試通過標示；變更提到預設外掛預檢 120 秒逾時、AppImage 更新回報、Docker volume 用量及多項外掛與 gateway 修正 |
| **v0.23.5** | 2026-11-28 約 03:20 | **目前最新穩定版**；patch release，彙整約 338 個 PR |
| rc.1-v0.23.5 | 2026-11-28 約 02:09 | v0.23.5 候選版 |

來源：[releases feed](https://github.com/NousResearch/hermes-agent/releases.atom)、[Releases](https://github.com/NousResearch/hermes-agent/releases)。

---

## 4. 社群討論與已知問題

新增 issue（皆為使用者回報，是否成立尚待維護者確認）：

| Issue | 說明 |
|------|------|
| [#161347](https://github.com/NousResearch/hermes-agent/issues/161347) | 情境壓縮會讓已過期的委派任務重新啟用（bug） |
| [#161346](https://github.com/NousResearch/hermes-agent/issues/161346) | 託管群組聊天的後續訊息遺失先前的聊天室脈絡（bug） |
| [#161342](https://github.com/NousResearch/hermes-agent/issues/161342) | 寫入防護與檢查涵蓋範圍小於預期，且失效時預設放行（P3，security） |
| [#161341](https://github.com/NousResearch/hermes-agent/issues/161341) | 核准機制與 `approvals.deny` 漏掉指令的其他寫法（P3，security） |
| [#161340](https://github.com/NousResearch/hermes-agent/issues/161340) | Python `AIAgent` 忽略 config.yaml 的停用工具集、核准與 shell hook（P3，security） |
| [#161321](https://github.com/NousResearch/hermes-agent/issues/161321) | `GET /v1/skills` 因非預期的關鍵字參數丟出 TypeError（P2 bug） |
| [#161318](https://github.com/NousResearch/hermes-agent/issues/161318) | 桌面版更新時，將連結的外掛回報為「找不到」（P2 bug） |
| [#161317](https://github.com/NousResearch/hermes-agent/issues/161317) | gateway 啟動的回合中切換 ACP 模式會失敗（-32603，P2 bug） |
| [#161316](https://github.com/NousResearch/hermes-agent/issues/161316) | v0.23.5：外掛目錄冷啟動延遲 gateway 的 profile 重新掃描與還原（P2 perf） |
| [#161299](https://github.com/NousResearch/hermes-agent/issues/161299) | Live Bot Screen 無法在 SSH profile 上顯示或控制桌面（P2 bug） |

功能提案：[#161326](https://github.com/NousResearch/hermes-agent/issues/161326)（讓外掛可在派發前以政策 API 阻擋新的 worker）、[#161307](https://github.com/NousResearch/hermes-agent/issues/161307)（Matrix 外掛支援 reaction）。

來源：[Issues](https://github.com/NousResearch/hermes-agent/issues?q=is%3Aissue+sort%3Acreated-desc)。

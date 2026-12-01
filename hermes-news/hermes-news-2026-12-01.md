# Hermes-Agent 每日情報 — 2026-12-01

> 資料來源涵蓋截至 2026-12-01 UTC 過去 24 小時內可查詢到的最新公開資訊。

---

## 1. 今日重點摘要

1. **過去 24 小時無正式版更新，目前穩定版仍為 v0.23.5**（2026-11-28 發布）。releases feed 中未見新的穩定版標籤。（[releases feed](https://github.com/NousResearch/hermes-agent/releases.atom)）

2. **canary 持續每日多次產出**，最新為 `canary.20261130T232922Z-v0.23.5`（12-01 約 02:37 UTC），內容包含可選用的 Matrix 離線補訊、大量新增外掛目錄項目，以及 releases、cron、gateway、uninstall 等修正。（[該 canary](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261130T232922Z-v0.23.5)）

3. **v0.23.6 候選版近 24 小時未再出現新動靜**，最近一次為 `rc.2-v0.23.6`（11-29）。（[rc.2-v0.23.6](https://github.com/NousResearch/hermes-agent/releases/tag/rc.2-v0.23.6)）

---

## 2. LLM 串接實戰回報

- **GPT（經 AWS Bedrock）**：[#162138](https://github.com/NousResearch/hermes-agent/issues/162138) 回報 Bedrock Converse 路徑從未把 reasoning effort 傳給 OpenAI GPT 模型（P2 bug，使用者回報，尚待維護者確認）。
- Claude／Gemini／本地模型：過去 24 小時未查到特定的串接實戰回報，不予編造。

---

## 3. 版本與 release 動態

| 版本 | 時間（UTC） | 說明 |
|------|----------|------|
| [canary.20261130T232922Z-v0.23.5](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261130T232922Z-v0.23.5) | 2026-12-01 約 02:37 | 大型 canary：可選的 Matrix 補訊、多項外掛目錄項目、多處修正 |
| [canary.20261130T212020Z-v0.23.5](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261130T212020Z-v0.23.5) | 2026-11-30 21:20 | 僅 build 中繼資料 |
| [canary.20261130T162345Z-v0.23.5](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261130T162345Z-v0.23.5) | 2026-11-30 16:23 | 僅 build 中繼資料 |
| [canary.20261130T140414Z-v0.23.5](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261130T140414Z-v0.23.5) | 2026-11-30 14:04 | 僅 build 中繼資料 |
| [canary.20261130T065826Z-v0.23.5](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261130T065826Z-v0.23.5) | 2026-11-30 約 08:28 | 修正：外掛工具位於核心 toolset 時，不再連帶啟用該 toolset |
| **v0.23.5** | 2026-11-28 | **目前最新穩定版** |

來源：[releases feed](https://github.com/NousResearch/hermes-agent/releases.atom)。

---

## 4. 社群討論與已知問題

新增 issue（皆為使用者回報，是否成立尚待維護者確認）：

| Issue | 說明 |
|------|------|
| [#162144](https://github.com/NousResearch/hermes-agent/issues/162144) | 鎖定任一 skill 後，每次本機 terminal／write_file／patch 呼叫都會走訪所有 skills 根目錄（P2，效能） |
| [#162138](https://github.com/NousResearch/hermes-agent/issues/162138) | Bedrock Converse 未傳送 reasoning effort 給 GPT 模型（P2 bug） |
| [#162109](https://github.com/NousResearch/hermes-agent/issues/162109) | Gateway：turn 進行中送出的回覆遺失 [Replying to] 指標（P2 bug） |
| [#162105](https://github.com/NousResearch/hermes-agent/issues/162105) | Desktop 啟動時對每個呼叫端重複展開完整 fleet 名單（P2，效能） |
| [#162096](https://github.com/NousResearch/hermes-agent/issues/162096) | 外掛探索讀取錯誤導致 dashboard 驗證閘將 gateway 以 exit 78 停住（P3 bug） |
| [#162149](https://github.com/NousResearch/hermes-agent/issues/162149) | 雲端瀏覽器供應商失敗時，提供關閉本機 Chromium 後備的選項（功能提案，security） |
| [#162169](https://github.com/NousResearch/hermes-agent/issues/162169) | 如何檢視單一 Desktop 工作階段實際生效的工具（功能提案） |
| [#162148](https://github.com/NousResearch/hermes-agent/issues/162148) | Bot Screen 分頁無法彈出為獨立視窗（功能提案） |

來源：[Issues](https://github.com/NousResearch/hermes-agent/issues?q=is%3Aissue+sort%3Acreated-desc)。

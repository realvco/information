# Hermes-Agent 每日情報 — 2026-12-02

> 資料來源涵蓋截至 2026-12-02 UTC 過去 24 小時內可查詢到的最新公開資訊。

---

## 1. 今日重點摘要

1. **過去 24 小時無正式版更新，目前穩定版仍為 v0.23.5**（2026-11-28 發布，沿用前日情報）。releases feed 近期只見 canary 與 rc 標籤。（[releases feed](https://github.com/NousResearch/hermes-agent/releases.atom)）

2. **v0.23.6 候選版推進至 rc.3**，發布於 2026-12-02 00:56 UTC，feed 僅有 build 中繼資料，無 release notes。（[rc.3-v0.23.6](https://github.com/NousResearch/hermes-agent/releases/tag/rc.3-v0.23.6)）

3. **canary 持續產出**，12-01 的 canary 含 Kanban spawn-cap 處理與過期 session 清理修正。（[canary.20261201T024413Z-v0.23.5](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261201T024413Z-v0.23.5)）

---

## 2. LLM 串接實戰回報

- **GPT／OpenAI**：[#162656](https://github.com/NousResearch/hermes-agent/issues/162656) 為使用者提出的 ChatGPT Plus 在 v0.23.5 的相容設定問題（標籤 provider/openai、area/auth），尚待維護者回應。
- Claude／Gemini／本地模型：過去 24 小時未查到特定的串接實戰回報，不予編造。

---

## 3. 版本與 release 動態

| 版本 | 時間（UTC） | 說明 |
|------|----------|------|
| [rc.3-v0.23.6](https://github.com/NousResearch/hermes-agent/releases/tag/rc.3-v0.23.6) | 2026-12-02 00:56 | v0.23.6 候選版第 3 次，僅中繼資料 |
| [canary.20261201T070101Z-v0.23.5](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261201T070101Z-v0.23.5) | 2026-12-01 07:01 | 僅中繼資料 |
| [canary.20261201T024413Z-v0.23.5](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261201T024413Z-v0.23.5) | 2026-12-01 05:32 | Kanban spawn-cap、過期 session 清理修正；Desktop smoke test 通過 |
| [canary.20261130T232922Z-v0.23.5](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261130T232922Z-v0.23.5) | 2026-12-01 02:37 | 可選用的 Matrix 離線補訊、外掛目錄新增，以及 releases、cron、installer 等修正 |
| **v0.23.5** | 2026-11-28 | **目前最新穩定版** |

來源：[releases feed](https://github.com/NousResearch/hermes-agent/releases.atom)。

---

## 4. 社群討論與已知問題

新增 issue（皆為使用者回報，是否成立尚待維護者確認）：

| Issue | 說明 |
|------|------|
| [#162659](https://github.com/NousResearch/hermes-agent/issues/162659) | TUI 在 turn 進行中因 Ink 重繪造成 CPU 負載，輸入幾乎無法使用（P2，效能；2 則留言） |
| [#162644](https://github.com/NousResearch/hermes-agent/issues/162644) | 機敏字串遮蔽會吃掉運算子，使核准卡片上兩個指令被合併成一個（security；3 則留言） |
| [#162631](https://github.com/NousResearch/hermes-agent/issues/162631) | Desktop 工作階段繞過 MCP 信任閘（security） |
| [#162697](https://github.com/NousResearch/hermes-agent/issues/162697) | 外掛的 approve 指令可能蓋過引擎的指令防護（功能提案） |
| [#162694](https://github.com/NousResearch/hermes-agent/issues/162694) / [#162695](https://github.com/NousResearch/hermes-agent/issues/162695) | 腳本／Kanban／webhook 工作階段，以及 @file／@folder 內容，被當成主要情境同步進 memory provider（bug） |
| [#162683](https://github.com/NousResearch/hermes-agent/issues/162683) | 在 OS 層級沙箱中執行 Hermes 的現場回報 |
| [#162625](https://github.com/NousResearch/hermes-agent/issues/162625) | 三個 skills 索引描述是主題標籤而非觸發條件（P2 bug） |
| [#162622](https://github.com/NousResearch/hermes-agent/issues/162622) | 內部外掛目錄鏡像被 managed-build 政策閘擋下（P2 bug） |

來源：[Issues](https://github.com/NousResearch/hermes-agent/issues?q=is%3Aissue+sort%3Acreated-desc)。

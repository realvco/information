# Hermes-Agent 每日情報 — 2026-12-03

> 資料來源涵蓋截至 2026-12-03 UTC 過去 24 小時內可查詢到的最新公開資訊。

---

## 1. 今日重點摘要

1. **v0.23.6 正式版已發布，目前穩定版為 v0.23.6**（2026-12-02 05:35 UTC，距上次 v0.23.5 約 4 天）。本版彙整約 586 個 PR，完整整理過的 release notes 預告將隨 v0.24.0 一併發布。（[v0.23.6](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.6)）

2. **兩項可能影響現有設定的變更**：Feishu/Lark、QQ Bot、DingTalk、Weixin 改為外掛形式（既有使用者會自動安裝外掛）；ByteRover 與 RetainDB 兩個記憶 provider 被移除。（[v0.23.6](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.6)）

3. **斜線指令有整併**：`/verbose` 成為統一的細節指令，部分指令併入上層指令；頁面未列出受影響的具體清單，依賴舊指令名稱的腳本請自行驗證。（[v0.23.6](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.6)）

---

## 2. LLM 串接實戰回報

- v0.23.6 提到 Agent-CLI provider 可在單一 profile 內併用多組登入、模型選單顯示窗口方案模型的費用倍率，以及狀態列與 `/usage` 顯示 prompt cache 狀態（是否仍有效、剩餘時間）。（[v0.23.6](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.6)）
- [#163259](https://github.com/NousResearch/hermes-agent/issues/163259)：使用者回報 MCP 登入在未設定 `oauth.scope` 時，會要求伺服器端全部 scope（以 Gmail MCP 為例為 20 項，含 gmail.send）。尚待維護者確認。
- Claude／GPT／Gemini／本地模型：過去 24 小時未查到特定的串接實戰回報，不予編造。

---

## 3. 版本與 release 動態

| 版本 | 時間（UTC） | 說明 |
|------|----------|------|
| **[v0.23.6](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.6)** | 2026-12-02 05:35 | **目前最新穩定版**，patch release，約 586 個 PR |
| [canary.20261202T070040Z-v0.23.6](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261202T070040Z-v0.23.6) | 2026-12-02 07:00 | 僅中繼資料 |
| [rc.5-v0.23.6](https://github.com/NousResearch/hermes-agent/releases/tag/rc.5-v0.23.6) | 2026-12-02 04:25 | 候選版；rc.3、rc.4 已標記為 abandoned |
| v0.23.5 | 2026-11-28 | 前一穩定版 |

v0.23.6 新增項目（官方頁面僅列摘要）：Desktop／Web 的 Cron Inbox、`/loop --forever` 與 `--later`、每個聊天可切換的 `/mute`、Nous Portal 登入到期前的警示、Matrix 離線補訊（選用）、WhatsApp Web 版本可在 `config.yaml` 固定、llm-wiki skill 的 typed-graph 模式（選用）、外掛目錄新增項目。

升級方式：CLI 執行 `hermes update`；Docker 拉取 `nousresearch/hermes-agent:stable`；Desktop 安裝檔本版未更新，待下次打包。

來源：[releases feed](https://github.com/NousResearch/hermes-agent/releases.atom)、[v0.23.6](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.6)。

---

## 4. 社群討論與已知問題

新增 issue（皆為使用者回報，是否成立尚待維護者確認）：

| Issue | 說明 |
|------|------|
| [#163256](https://github.com/NousResearch/hermes-agent/issues/163256) | Desktop 編輯／重送帶附件的訊息時出現「session not found」（P2） |
| [#163254](https://github.com/NousResearch/hermes-agent/issues/163254) | Desktop 重複顯示同一則完成回覆的通知，並漏掉下一則（P2） |
| [#163235](https://github.com/NousResearch/hermes-agent/issues/163235) | Desktop REST 連線在短暫停滯後約 50 分鐘無法恢復（P2） |
| [#163241](https://github.com/NousResearch/hermes-agent/issues/163241) | ACPClient 無條件取消所有 `session/request_permission`，導致 provider CLI 自有工具全被拒絕（P2） |
| [#163263](https://github.com/NousResearch/hermes-agent/issues/163263) | 自動標題在結構化內容區塊上失敗：`'list' object has no attribute 'strip'`（P2） |
| [#163249](https://github.com/NousResearch/hermes-agent/issues/163249) | Telegram 在回合結束後「typing…」狀態持續數小時（P3） |
| [#163259](https://github.com/NousResearch/hermes-agent/issues/163259) | MCP 登入預設要求全部 scope（type/security，P3） |

另有多則 Desktop 改版（redesign）的版面問題，例如 [#163234](https://github.com/NousResearch/hermes-agent/issues/163234)、[#163231](https://github.com/NousResearch/hermes-agent/issues/163231)。

來源：[Issues](https://github.com/NousResearch/hermes-agent/issues?q=is%3Aissue+sort%3Acreated-desc)。

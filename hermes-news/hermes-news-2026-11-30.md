# Hermes-Agent 每日情報 — 2026-11-30

> 資料來源涵蓋截至 2026-11-30 UTC 過去 24 小時內可查詢到的最新公開資訊。

---

## 1. 今日重點摘要

1. **過去 24 小時無重大更新，目前穩定版仍為 v0.23.5**（2026-11-28 約 03:20 UTC 發布）。（[releases feed](https://github.com/NousResearch/hermes-agent/releases.atom)）

2. **v0.23.6 第二個候選版再度被廢棄**：`rc.2-v0.23.6`（11-29 約 20:37 UTC）之後，約 22:50 UTC 出現 `abandoned-rc.2-v0.23.6`，feed 未說明原因；連續兩次候選版皆未成為正式版。（[releases feed](https://github.com/NousResearch/hermes-agent/releases.atom)）

3. **canary 持續每日產出**，仍以 v0.23.5 為基底（見第 3 節）。

---

## 2. LLM 串接實戰回報

- 過去 24 小時新增 issue 中，未查到 Claude／GPT／Gemini 等特定廠商的串接實戰回報，不予編造。
- 本地／自架模型相關：[#161642](https://github.com/NousResearch/hermes-agent/issues/161642) 提出為自架模型提供 reasoning-effort 選項（功能提案，P3）。
- 與 API 格式相關：[#161657](https://github.com/NousResearch/hermes-agent/issues/161657) 討論 chat completions 對用戶端對話與內嵌圖片的處理（P2 功能提案）。

---

## 3. 版本與 release 動態

| 版本 | 時間（UTC） | 說明 |
|------|----------|------|
| abandoned-rc.2-v0.23.6 | 2026-11-29 約 22:50 | v0.23.6 第二次候選版被標為廢棄；無說明 |
| rc.2-v0.23.6 | 2026-11-29 約 20:37 | v0.23.6 第二次候選版；無變更說明 |
| canary.20261129T161541Z-v0.23.5 | 2026-11-29 約 17:34 | 含 macOS／Windows 桌面版下載；OpenMail 更新，以及多項 loop、cache 與桌面版修正 |
| canary.20261129T064533Z-v0.23.5 | 2026-11-29 約 07:50 | 新增 Linux AppImage 工具與外掛目錄項目，並有多項將功能移出核心後的修正 |
| **v0.23.5** | 2026-11-28 約 03:20 | **目前最新穩定版**；彙整約 338 個 PR，完整說明預計隨 v0.24.0 提供 |

來源：[releases feed](https://github.com/NousResearch/hermes-agent/releases.atom)、[Releases](https://github.com/NousResearch/hermes-agent/releases)。

---

## 4. 社群討論與已知問題

新增 issue（皆為使用者回報，是否成立尚待維護者確認）：

| Issue | 說明 |
|------|------|
| [#161650](https://github.com/NousResearch/hermes-agent/issues/161650) | Windows 終端機包裝層出現 unexpected EOF（P2 bug） |
| [#161636](https://github.com/NousResearch/hermes-agent/issues/161636) | 更新後 Windows 桌面版啟動時凍結（P2 bug） |
| [#161632](https://github.com/NousResearch/hermes-agent/issues/161632) | Nix 安裝無法延遲安裝 keychain extra（P3 bug） |
| [#161669](https://github.com/NousResearch/hermes-agent/issues/161669) | PII 隱私功能應遮蔽寄件者名稱（P3，security） |
| [#161634](https://github.com/NousResearch/hermes-agent/issues/161634) | 經營運者核准的私有 MCP server 安裝機制（P3，security） |
| [#161658](https://github.com/NousResearch/hermes-agent/issues/161658) | 沙盒提供唯讀 Docker bind mount 選項（功能提案） |
| [#161623](https://github.com/NousResearch/hermes-agent/issues/161623) | RFC：將反覆發生的失敗轉為可強制執行的規則 |
| [#161621](https://github.com/NousResearch/hermes-agent/issues/161621) | 自動復原機制隱藏了上游錯誤細節（功能提案） |

另有數則被標為重複而關閉（如 [#161664](https://github.com/NousResearch/hermes-agent/issues/161664) gateway 在 event loop 上阻塞式 fsync）。

來源：[Issues](https://github.com/NousResearch/hermes-agent/issues?q=is%3Aissue+sort%3Acreated-desc)。

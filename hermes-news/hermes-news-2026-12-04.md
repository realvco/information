# Hermes-Agent 每日情報 — 2026-12-04

> 資料來源涵蓋截至 2026-12-04 UTC 過去 24 小時內可查詢到的最新公開資訊。

---

## 1. 今日重點摘要

1. **過去 24 小時無重大更新，目前穩定版仍為 v0.23.6。** 唯一新增的 release 項目是自動產生的 canary 建置（2026-12-03 07:01 UTC），僅含中繼資料。（[releases feed](https://github.com/NousResearch/hermes-agent/releases.atom)、[v0.23.6](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.6)）

2. **v0.23.6 的兩項相容性變更仍值得留意**：Feishu/Lark、QQ Bot、DingTalk、Weixin 改為外掛；ByteRover 與 RetainDB 記憶 provider 已移除。完整整理的 release notes 預告隨 v0.24.0 發布。（[v0.23.6](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.6)）

---

## 2. LLM 串接實戰回報

- Claude／GPT／Gemini／本地模型：過去 24 小時未查到特定的串接實戰回報，不予編造。
- 自訂端點（custom endpoint）相關新 issue 兩則：[#163835](https://github.com/NousResearch/hermes-agent/issues/163835)（編輯器無法清除已儲存的 context_length）、[#163834](https://github.com/NousResearch/hermes-agent/issues/163834)（自訂端點忽略磁碟上已有的 models.dev 項目）。皆為使用者回報，尚待維護者確認。
- [#163794](https://github.com/NousResearch/hermes-agent/issues/163794)：prompt-cache warmer 可能在憑證更新期間、取消之後仍送出請求（P3）。

---

## 3. 版本與 release 動態

| 版本 | 時間（UTC） | 說明 |
|------|----------|------|
| **[v0.23.6](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.6)** | 2026-12-02 05:35 | **目前最新穩定版**，約 586 個 PR |
| [canary.20261203T070141Z-v0.23.6](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261203T070141Z-v0.23.6) | 2026-12-03 07:01 | 自動 canary，僅中繼資料 |

升級方式：CLI 執行 `hermes update`。

---

## 4. 社群討論與已知問題

2026-12-04 新增 issue 摘選（皆為使用者回報，是否成立尚待維護者確認）：

| Issue | 說明 |
|------|------|
| [#163833](https://github.com/NousResearch/hermes-agent/issues/163833) | 全新 checkout 中的 git pre-commit hook 會對預設 Hermes home 執行 setup（P2） |
| [#163825](https://github.com/NousResearch/hermes-agent/issues/163825) | Docker 後端：browser_exec 截圖被寫入主機的設定目錄（P2） |
| [#163818](https://github.com/NousResearch/hermes-agent/issues/163818) | Plugin API hot mount 對第二個並行的首次請求回 404（P2） |
| [#163817](https://github.com/NousResearch/hermes-agent/issues/163817) | Windows 應用程式安裝版執行 `browser-harness --update` 失敗（P2） |
| [#163812](https://github.com/NousResearch/hermes-agent/issues/163812) | macOS Desktop 輸入框沒有拼字檢查底線（P2） |
| [#163791](https://github.com/NousResearch/hermes-agent/issues/163791) | verify-on-stop：暫存目錄位於專案根目錄內時無法進行臨時驗證（P2） |

另有數則功能建議，例如 [#163796](https://github.com/NousResearch/hermes-agent/issues/163796)（Desktop 封存聊天的復原）、[#163838](https://github.com/NousResearch/hermes-agent/issues/163838)（Agents 頁面顯示 Bot Mode 名單）。

來源：[Issues](https://github.com/NousResearch/hermes-agent/issues?q=is%3Aissue+sort%3Acreated-desc)。

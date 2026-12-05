# Hermes-Agent 每日情報 — 2026-12-05

> 資料來源涵蓋截至 2026-12-05 UTC 過去 24 小時內可查詢到的最新公開資訊。

---

## 1. 今日重點摘要

1. **過去 24 小時無重大更新，目前穩定版仍為 v0.23.6。** 唯一新增的 release 項目是 2026-12-04 的夜間 canary 建置，內容為外掛目錄（plugin catalog）更新、MCP 重構與桌面版 UI 修正；macOS 與 Windows 安裝冒煙測試通過。canary 非穩定版，不建議正式環境使用。（[canary.20261204T064749Z-v0.23.6](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261204T064749Z-v0.23.6)、[releases feed](https://github.com/NousResearch/hermes-agent/releases.atom)）

2. **v0.23.6 的相容性變更仍值得留意**：Feishu/Lark、QQ Bot、DingTalk、Weixin 改為外掛；ByteRover 與 RetainDB 記憶 provider 已移除。（[v0.23.6](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.6)）

---

## 2. LLM 串接實戰回報

過去 24 小時未查到 Claude／GPT／Gemini／本地模型的特定串接實戰回報，不予編造。

---

## 3. 版本與 release 動態

| 版本 | 時間（UTC） | 說明 |
|------|----------|------|
| **[v0.23.6](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.6)** | 2026-12-02 05:35 | **目前最新穩定版**，彙整約 586 個 PR |
| [canary.20261204T064749Z-v0.23.6](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261204T064749Z-v0.23.6) | 2026-12-04 08:04 | 夜間 canary：plugin catalog 更新、MCP 重構、桌面 UI 修正 |

升級方式：CLI 執行 `hermes update`。

---

## 4. 社群討論與已知問題

本次執行環境無法讀取 GitHub issues 與討論串，且網路搜尋未查到過去 24 小時的新社群討論，故今日不列新增 issue，以免誤報。前一日整理的 issue 請見 [2026-12-04 情報](hermes-news-2026-12-04.md)；最新狀態請見 [Issues](https://github.com/NousResearch/hermes-agent/issues?q=is%3Aissue+sort%3Acreated-desc)。

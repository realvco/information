# Hermes-Agent 每日情報 — 2026-12-08

> 資料來源涵蓋截至 2026-12-08 UTC 過去 24 小時內可查詢到的最新公開資訊。

---

## 1. 今日重點摘要

1. **過去 24 小時無重大更新，目前穩定版仍為 v0.23.6。** 12-07 當天 releases feed 僅新增多個自動夜間 canary 建置（最新為 12-07 23:50 UTC），皆無釋出說明；canary 非穩定版，不建議正式環境使用。（[releases feed](https://github.com/NousResearch/hermes-agent/releases.atom)、[最新 canary](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261207T235023Z-v0.23.6)）

2. **v0.23.6 的相容性變更仍值得留意**：Feishu/Lark、QQ Bot、DingTalk、Weixin 改為外掛；ByteRover 與 RetainDB 記憶 provider 已移除；完整整理過的 release notes 延至 v0.24.0。（[v0.23.6](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.6)）

---

## 2. LLM 串接實戰回報

過去 24 小時未查到 Claude／GPT／Gemini／本地模型的特定串接實戰回報，不予編造。

---

## 3. 版本與 release 動態

| 版本 | 時間（UTC） | 說明 |
|------|----------|------|
| **[v0.23.6](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.6)** | 2026-12-02 05:35 | **目前最新穩定版** |
| [canary.20261207T235023Z-v0.23.6](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261207T235023Z-v0.23.6) | 2026-12-07 23:50 | 夜間 canary，無釋出說明 |
| [canary.20261207T210636Z-v0.23.6](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261207T210636Z-v0.23.6) | 2026-12-07 21:06 | 夜間 canary，無釋出說明 |
| [canary.20261207T160921Z-v0.23.6](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261207T160921Z-v0.23.6) | 2026-12-07 16:09 | 夜間 canary，無釋出說明 |
| [canary.20261207T065737Z-v0.23.6](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261207T065737Z-v0.23.6) | 2026-12-07 06:57 | 夜間 canary，無釋出說明 |

另有一筆開發用 tag [pre-rebase-165515-r5](https://github.com/NousResearch/hermes-agent/releases/tag/pre-rebase-165515-r5)（desktop 相關重構，將 `redialMovedProfile` 移出 `use-gateway-boot`），屬內部分支標記，非正式釋出。

升級方式：CLI 執行 `hermes update`。

---

## 4. 社群討論與已知問題

本次執行環境無法讀取 GitHub issues 與討論串，且網路搜尋未查到過去 24 小時的新社群討論或官方公告，故今日不列新增 issue，以免誤報。最新狀態請見 [Issues](https://github.com/NousResearch/hermes-agent/issues?q=is%3Aissue+sort%3Acreated-desc)。

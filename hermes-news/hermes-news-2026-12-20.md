# Hermes-Agent 每日情報 — 2026-12-20

> 資料來源涵蓋截至 2026-12-20 UTC 過去 24 小時內可查詢到的最新公開資訊。

---

## 1. 今日重點摘要

1. **目前穩定版仍為 v1.0.7（標示 Latest），過去 24 小時無新的穩定版。** 這是涵蓋 148 個 PR 的 patch 版本，完整整理版說明延到 v1.1.0。（[v1.0.7](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.7)）

2. **新預發布版 canary.20261219T064340Z-v1.0.7（12-19 07:24，頁面未標時區）。** 重點為 Desktop 自訂強調色、側邊欄標頭操作，以及多項 429 速率限制重置處理修正。（[canary release](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261219T064340Z-v1.0.7)）

3. **安全強化持續進行。** 此 canary 包含：ComfyUI 憑證與提交內容限定在設定的來源、視覺探測不再把其他 provider 的執行期金鑰送往被探測的網址、匯入 profile 時不帶入對方已儲存的核准、外掛更新若會啟用原本停用的外掛須經確認。（[canary release](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261219T064340Z-v1.0.7)）

---

## 2. LLM 串接實戰回報

過去 24 小時未查到第三方的實戰回報，不予編寫。官方 release 說明中與模型相關的項目如下：

- **Gemini**：canary 將 Google 的 Gemini Helium 加入 OpenRouter 精選清單，並支援其最低思考下限（minimal thinking floor）。（[canary](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261219T064340Z-v1.0.7)）
- **Claude／Bedrock**：工具 ID 修復後，replay 維持配對。（同上）
- **Codex**：以端點規則決定閒置 replay 的資格，且 Codex home 檔案不會出現在回覆與上傳中。（同上）
- **GPT、本地模型**：此 canary 未列出特定變動。

---

## 3. 版本與 release 動態

| 版本 | 時間（頁面顯示，未標時區） | 說明 |
|------|----------|------|
| [canary.20261219T064340Z-v1.0.7](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261219T064340Z-v1.0.7) | 12-19 07:24 | 預發布（immutable）；macOS DMG/ZIP（arm64）、Windows MSIX（arm64／x64）冒煙測試皆通過 |
| **[v1.0.7](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.7)** | 12-18 07:05 | **目前最新穩定版** |
| [canary.20261218T064609Z-v1.0.6](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261218T064609Z-v1.0.6) | 12-18 07:22 | 預發布；Hosted Artifacts 讀取內容視為不受信任的工具輸出 |
| [canary.20261217T064500Z-v1.0.6](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261217T064500Z-v1.0.6) | 12-17 07:22 | 預發布；外掛可呼叫 Nous Portal |

**canary.20261219 其他修正**：Gateway 的 detached worker 交接、語音訊息與 Telegram 回覆路由；cron 過期 monitor commit 與委派重試；Desktop 效能（減少 GPU 背景模糊、box-shadow 重繪與隱藏分頁動畫）。（[canary](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261219T064340Z-v1.0.7)）

**升級方式**：CLI 執行 `hermes update`；Docker 拉取 `:stable` 標籤；Desktop 使用內建更新。（[v1.0.7](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.7)）

---

## 4. 社群討論與已知問題

過去 24 小時未查到可靠的第三方討論。本次執行環境無法讀取 GitHub issues，故不列新增 issue，以免誤報；最新狀態請見 [Issues](https://github.com/NousResearch/hermes-agent/issues?q=is%3Aissue+sort%3Acreated-desc)。

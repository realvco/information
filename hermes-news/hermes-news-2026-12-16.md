# Hermes-Agent 每日情報 — 2026-12-16

> 資料來源涵蓋截至 2026-12-16 UTC 過去 24 小時內可查詢到的最新公開資訊。

---

## 1. 今日重點摘要

1. **過去 24 小時無重大更新，目前穩定版仍為 v1.0.4。** 該版於 12-14 發布，為整合約 146 個已合併 PR 的補丁版，完整整理過的更新說明延後到 v1.1.0。（[releases](https://github.com/NousResearch/hermes-agent/releases)）

2. **新增一個預發布版 canary.20261215T065603Z-v1.0.4。** 頁面顯示 12-15 07:36 發布，加入 Icarus 桌面版 companion、在 turn-end hook 標示 provider 失敗類型，並含多項 Research 引用、機密遮罩（secret-masking）、Quick Entry、語音與 TTS 修正。（[releases](https://github.com/NousResearch/hermes-agent/releases)）

---

## 2. LLM 串接實戰回報

過去 24 小時未查到第三方的 Claude／GPT／Gemini／本地模型實戰回報，不予編寫。官方動態僅有 canary 版在 turn-end hook 標示 provider 失敗類型，有助於除錯各家 provider 的錯誤（預發布，見 [releases](https://github.com/NousResearch/hermes-agent/releases)）。

---

## 3. 版本與 release 動態

| 版本 | 時間（依頁面顯示，未標註時區） | 說明 |
|------|----------|------|
| [canary.20261215T065603Z-v1.0.4](https://github.com/NousResearch/hermes-agent/releases) | 12-15 07:36 | 預發布；Icarus companion、provider 失敗類型、Research／機密遮罩／語音修正 |
| **[v1.0.4](https://github.com/NousResearch/hermes-agent/releases)** | 12-14 15:00 | **目前最新穩定版**；約 146 個已合併 PR；Windows 桌面版自 v1.0.3 更新後需手動重開 |
| [canary.20261214T150348Z-v1.0.4](https://github.com/NousResearch/hermes-agent/releases) | 12-14 16:06 | 預發布；GPT-Live on Nous 預設語音、agentread 外掛、設定檔遷移鎖 |
| [v1.0.3](https://github.com/NousResearch/hermes-agent/releases) | 12-12 20:35 | 前一個穩定版；Gemini Transcribe 1 STT、`/compress` 重用摘要 |

註：頁面時間未標年份與時區，以官方頁面為準。

---

## 4. 社群討論與已知問題

過去 24 小時未查到可靠的第三方討論。已知事項：Windows 桌面版從 v1.0.3 更新到 v1.0.4 後需手動重開應用程式（見 [releases](https://github.com/NousResearch/hermes-agent/releases)）。本次執行環境無法讀取 GitHub issues，故不列新增 issue，以免誤報；最新狀態請見 [Issues](https://github.com/NousResearch/hermes-agent/issues?q=is%3Aissue+sort%3Acreated-desc)。

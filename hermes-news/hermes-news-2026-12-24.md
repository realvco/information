# Hermes-Agent 每日情報 — 2026-12-24

> 資料來源涵蓋截至 2026-12-24 UTC 過去 24 小時內可查詢到的最新公開資訊。

---

## 1. 今日重點摘要

1. **新穩定版 v1.1.0「The Marquee Release」於 12-23 20:36（頁面顯示，未標時區）發布，目前穩定版為 v1.1.0。** 主打影片生成（更多模型，含鏡頭與分鏡控制）與 beta 版 Python plugin SDK（`hermes_sdk`）。（[v1.1.0](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.0)）

2. **v1.1.0 其他變更：** 電腦操作可一次規劃多個步驟而更快；語音聊天回應約 1.2–2.2 秒；背景壓縮（compaction）、網路中斷後最長 6 小時的復原，以及 `/goal` 最多 250 輪；新增 `hermes machines add` 管理多台機器。 （[v1.1.0](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.0)）

3. **注意行為變更：skill 的搜尋、安裝與更新不再使用 Skills.sh 與 ClawHub。** 依賴這兩個來源的使用者升級前請先確認。（[v1.1.0](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.0)）

---

## 2. LLM 串接實戰回報

過去 24 小時未查到第三方的 Claude／GPT／Gemini／本地模型實戰回報，不予編寫。（Opus 5.6／Sonnet 5.6 支援已於 12-22 canary 加入，見[昨日情報](hermes-news-2026-12-23.md)。）

---

## 3. 版本與 release 動態

| 版本 | 時間（頁面顯示，未標時區） | 說明 |
|------|----------|------|
| **[v1.1.0](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.0)** | 12-23 20:36 | **目前最新穩定版**；內容見上方 |
| [canary.20261223T203905Z-v1.1.0](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261223T203905Z-v1.1.0) | 12-23 21:26 | 預發布；macOS（Apple Silicon）與 Windows（x64／ARM64）桌面版建置，冒煙測試通過；含已撤銷 skill 清單、更多 SDK 綁定、peer 與 agent 工作區間的檔案傳輸 |
| [canary.20261222T064612Z-v1.0.8](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261222T064612Z-v1.0.8) | 12-22 07:29 | 預發布；Opus 5.6／Sonnet 5.6 |

完整清單見 [Releases](https://github.com/NousResearch/hermes-agent/releases)。

---

## 4. 社群討論與已知問題

以下為 issues 清單最新幾筆，皆為單一回報，僅列標題，不代表已確認的普遍問題：

- [#175541](https://github.com/NousResearch/hermes-agent/issues/175541)：config.yaml 中多出的 `\]` 會讓 Hermes 無法啟動，且更新檢查也失敗而無法自我修復（P2 bug）。
- [#175540](https://github.com/NousResearch/hermes-agent/issues/175540)：agent 宣告下一步後，純文字回覆結束該輪而停住（P2 bug）。
- [#175524](https://github.com/NousResearch/hermes-agent/issues/175524)：Hosted rooms 閒置時 gateway 仍占用約 1 顆 CPU 核心（P2 效能）。
- [#175522](https://github.com/NousResearch/hermes-agent/issues/175522)：Desktop bootstrap 會靜默覆寫本地修改過的 app bundle（P2 bug）。
- [#175525](https://github.com/NousResearch/hermes-agent/issues/175525)：GitHub 回應超過 60 秒時 `hermes update` 中止（已以重複回報關閉）。

未查到可靠的第三方社群討論。完整清單見 [Issues](https://github.com/NousResearch/hermes-agent/issues?q=is%3Aissue+sort%3Acreated-desc)。

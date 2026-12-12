# Hermes-Agent 每日情報 — 2026-12-12

> 資料來源涵蓋截至 2026-12-12 UTC 過去 24 小時內可查詢到的最新公開資訊。

---

## 1. 今日重點摘要

1. **Hermes-Agent 發布穩定版 v1.0.2（patch release），為目前最新穩定版。** releases 頁面顯示為 12-11 08:05（未標註時區）；補上 v1.0.1 缺少的 macOS、Windows、Linux 桌面版建置，並含桌面 UI 修正、`hermes import` 備份與還原修正、NixOS 模組修正。（[v1.0.2](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.2)）

2. **v1.0.2 為趕發布而豁免部分 CI 測試。** release 說明提到被豁免的包含一項因 CI 時序而失敗的 Webapp 分頁測試，以及部分 Windows 更新測試；使用 Windows 更新流程的人升級時宜多留意。（[v1.0.2](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.2)）

3. **canary 通道持續更新。** 預發布版 canary.20261211T065518Z-v1.0.1 加入 gateway `--listen` 覆寫參數、桌面版等待狀態指示，並移除 `HERMES_GATEWAY_LISTEN` 環境變數；用到該環境變數的部署需改用新參數。（[releases](https://github.com/NousResearch/hermes-agent/releases)）

---

## 2. LLM 串接實戰回報

過去 24 小時未查到第三方的 Claude／GPT／Gemini／本地模型實戰回報，不予編寫。

---

## 3. 版本與 release 動態

| 版本 | 時間（依頁面顯示，未標註時區） | 說明 |
|------|----------|------|
| **[v1.0.2](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.2)** | 12-11 08:05 | **目前最新穩定版**；補齊三平台桌面版建置、桌面 UI 與 `hermes import`、NixOS 修正 |
| [canary.20261211T065518Z-v1.0.1](https://github.com/NousResearch/hermes-agent/releases) | 12-11 07:32 | 預發布版；gateway `--listen`、桌面等待狀態指示 |
| [v1.0.1](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.1) | 12-11 00:41 | 前一個穩定版；彙整 v1.0.0 以來約 311 個已合併 PR，詳細說明預告留待 v1.1.0 |
| [v1.0.0](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.0) | 12-08 | 脫離 beta 的 1.0 版（媒體報導：[Impress Forest Watch](https://forest.watch.impress.co.jp/docs/news/2163214.html)） |

註：releases 頁面全文過長，僅讀取前段；頁面上的時間未標年份與時區，v1.0.1／v1.0.2 說明內文另記載日期為 12-10，與頁面顯示有出入，以官方頁面為準。

---

## 4. 社群討論與已知問題

除上述 v1.0.2 豁免部分 CI 測試外，過去 24 小時未查到可靠的第三方討論；網路搜尋結果多為聚合或 AI 生成的新聞稿，不予採用。本次執行環境無法讀取 GitHub issues，故不列新增 issue，以免誤報。最新狀態請見 [Issues](https://github.com/NousResearch/hermes-agent/issues?q=is%3Aissue+sort%3Acreated-desc)。

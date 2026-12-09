# Hermes-Agent 每日情報 — 2026-12-09

> 資料來源涵蓋截至 2026-12-09 UTC 過去 24 小時內可查詢到的最新公開資訊。

---

## 1. 今日重點摘要

1. **Hermes Agent v1.0.0「The Olympus Release」於 12-08 發布，成為目前最新穩定版。** 涵蓋自 v0.23.0 以來約 5,345 個合併 PR、3,340 個已關閉 issue，並彙整 v0.23.1–v0.23.6 的修補。（[v1.0.0 release](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.0)）

2. **Desktop／Webapp 全面改版並預設啟用，新增 Hermes Cloud 機器與常駐運作。** 新安裝預設登入時啟動；更新會等進行中的工作結束再重啟（`hermes update --force` 可強制）；`hermes setup` 簡化為一個問題，選免費模型不需帳號或 API 金鑰。（[v1.0.0 release](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.0)）

3. **升級前請注意多項破壞性變更**：舊版 `X-Webhook-Signature` 現在回傳 401，需改用 `X-Webhook-Signature-V2` 加 `X-Webhook-Timestamp`；飛書／微信／QQ Bot／釘釘／企業微信／元寶改為外掛；`/reload-mcp`、`/reload-skills` 改為 `/reload mcp`、`/reload skills`。（[v1.0.0 release](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.0)）

4. **此版以「豁免兩項 CI 測試」的方式發布。** 由維護者 @teknium1 豁免，說明為測試工具本身的失敗（Gemini e2e 測試預期的 provider 已移至 google 外掛；Windows x64 套件更新驗收讀到空的舊安裝資料夾），並稱產品路徑已驗證。這是官方說法，尚無獨立驗證。（[v1.0.0 release](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.0)）

5. **安全面強化**：無人值守的回合（cron、webhook、Kanban）不能合併、發布或推送到 `main`／`master`；只有管理員能在私人聊天啟用 `/yolo`。（[v1.0.0 release](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.0)）

---

## 2. LLM 串接實戰回報

以下皆為 v1.0.0 release notes 的官方說明，並非第三方實測回報；過去 24 小時未查到獨立的使用者實戰回報。

### Claude
- 新增 Claude Mythos 5.2（支援 `/fast` 模式與 1M context）與 Claude Fable 5.2。
- Claude 子代理共用幾乎整個 prompt cache；使用 Claude 訂閱且使用較新模型者，不再因舊版 Claude Code 版本被拒絕。（[v1.0.0](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.0)）

### GPT
- 新增 GPT-6.2 Astra 與 Sol（含 Pro），可經 OpenAI、Codex、OpenRouter 與 Nous Portal 使用；Codex 訂閱可選 900K context。同層子代理在 OpenAI 模型上共用 cache。（[v1.0.0](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.0)）

### Gemini
- 新增 Gemini 4 Neon、Hydrogen、Carbon（Nous Portal、OpenRouter、Vertex）；Solstice 採無狀態 Interactions API，思考過程會串流到聊天。（[v1.0.0](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.0)）

### 本地模型與其他
- 本地模型目錄新增 Qwen4 35B-A3B；其他本地模型變更 release notes 未說明。
- 其他託管模型：MiniMax-M4、M3.1-Flash、Amazon Ergo 1.0。
- 備援機制：觸發 fallback 時會顯示並附上供應商錯誤；短暫限流只讓金鑰停用 30 秒（原為一小時）；Codex 與 Anthropic 登入會輪替到健康的同組帳號。（[v1.0.0](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.0)）

---

## 3. 版本與 release 動態

| 版本 | 時間（UTC） | 說明 |
|------|----------|------|
| **[v1.0.0](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.0)** | 2026-12-08 12:23 | **目前最新穩定版**，The Olympus Release |
| [waived-rc.3-v1.0.0-1](https://github.com/NousResearch/hermes-agent/releases/tag/waived-rc.3-v1.0.0-1) | 2026-12-08 10:40 | 發布前的 RC 標記（CI 豁免），無釋出說明 |
| [canary.20261209T001517Z-v1.0.0](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261209T001517Z-v1.0.0) | 2026-12-09 00:15 | 夜間 canary，無釋出說明，非穩定版 |

其他 v1.0.0 重點：
- **遠端代理操作本機（選用，預設關閉）**：雲端、SSH 或遠端代理可在 Desktop 機器上執行指令、編輯檔案與操作畫面；設定於 Settings → Machines，危險指令仍需核准且會移除 API 金鑰。
- **Prompt cache**：`prompt_caching.cache_ttl` 預設 `auto`，閒置聊天會在快取到期前壓縮；每次請求約少送 2,600 個提示 token。
- **子代理**：可用 `delegate_task(action="continue")` 續跑；預設不設步數上限（可用 `delegation.max_iterations` 還原）。
- **MCP**：新增 `/mcp` 選單與 `hermes mcp`，改善重連與退避。
- **外掛生態**：目錄由 1,051 增至 2,918 項，Verified 層級由 9 增至 20。
- **其他變更**：Chromium 不再內建於 Desktop，首次使用瀏覽器時下載（約 200 MB）；Desktop 與 Web 建立的排程工作結果改送新的 Inbox；ByteRover、RetainDB 記憶 provider 改為 Hermes Labs 外掛；`SessionDB` 與 `hermes_state` 模組移除（外掛作者請留意，替代層將於 v0.27.0 移除）。

升級方式：CLI 執行 `hermes update`。（以上皆出自 [v1.0.0 release](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.0)）

---

## 4. 社群討論與已知問題

- release notes 沒有獨立的已知問題章節；最接近的是上述兩項被豁免的 CI 失敗，Windows 使用者升級後若遇到應用內更新異常，值得留意。
- 本次執行環境無法讀取 GitHub issues 與討論串，網路搜尋也未查到過去 24 小時的新社群討論，故不列新增 issue，以免誤報。最新狀態請見 [Issues](https://github.com/NousResearch/hermes-agent/issues?q=is%3Aissue+sort%3Acreated-desc)。
- 註：release 頁面內容過長，後段（約 50,000 字元）未能讀取，以上整理可能不完整。

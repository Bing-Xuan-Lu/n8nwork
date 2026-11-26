# CLAUDE.md — n8nwork 專案快速索引

## 專案概述
n8n 自動化工作流系統，各類通知推送到 Discord。

> ⚠️ **正式環境在 GCP VM，不在本機**（2026-06-23 起）。本機只是開發／備份端，
> `localhost:5678` **連不到**。改工作流、查執行記錄一律走 GCP（見〈GCP 正式環境〉）。

---

## 目錄結構

```
n8nwork/
├── docker-compose.gcp.yml  # 【正式】GCP VM 用（含 EXECUTIONS_DATA_PRUNE、512M 限制）
├── docker-compose.yml      # 本機開發用
├── .env                    # 私鑰（不 commit）: N8N_API_KEY, GOOGLE_AUTH 等（GCP VM 上沒有這支）
├── .mcp.json               # MCP server 設定（n8n API key 在此）
├── INSTALL.md              # 新環境安裝指南
├── flows/                  # 工作流 JSON 備份（手動同步，7 支）
├── bridge/
│   ├── ai-bridge.js        # 橋接伺服器 port 3001，Claude CLI → Gemini CLI fallback
│   │                        # （AI新聞推送已改直接呼叫 Gemini REST API，此橋接備用）
│   └── network-monitor.js  # 事件驅動 TLS 網路監控（連到 1.1.1.1:443），Windows 原生執行
├── scripts/                # Windows 啟動腳本（register-bridge-task.ps1、register-network-monitor-task.ps1）
└── docs/UPDATE.md          # Docker 更新/備份指南
```

---

## GCP 正式環境

> 🔒 **本 repo 是公開的**。GCP 專案名／機器名／Zone／SSH 帳號／Discord 頻道 ID 一律只寫佔位符，
> 實際值在私有 memory `gcp_deployment.md`（每場開場自動載入）。加任何識別性資訊前先想這一條。

- Instance `{VM_NAME}` ／ Zone `{ZONE}` ／ Project `{GCP_PROJECT}` ／ 帳號 `{SSH_USER}`
- n8n 是 VM 上的 Docker 容器 `n8n`，API 在 **VM 內部**的 `http://localhost:5678/api/v1`
- API Key：本機 `.env` 的 `N8N_API_KEY`（**VM 上沒有 `.env`**，key 一律從本機帶上去）
- VM 有 `python3`、**沒有 Node.js**；容器內**沒有 curl**（用 VM 的 curl 打 localhost:5678）
- Docker 操作要 `sudo`；`docker exec n8n n8n execute --id` 會搶 port 5679，**不能**用來測跑

**Git Bash 執行 gcloud**（bash 版是 python 包裝，只加 PATH 會噴 `exec: python: not found`）：
```bash
export CLOUDSDK_PYTHON="/c/Program Files (x86)/Google/Cloud SDK/google-cloud-sdk/platform/bundledpython/python.exe"
export PATH="$PATH:/c/Program Files (x86)/Google/Cloud SDK/google-cloud-sdk/bin"
```

> auto mode 分類器會擋「變更 production」與「自己改 settings.json 擴權」；**唯讀操作全部放行**。
> 需要 `permissions.allow` 有 `Bash(gcloud compute ssh:*)`、`Bash(gcloud compute scp:*)` 才能推變更。

**開 n8n 編輯器 UI（SSH tunnel）** — 只有「要用瀏覽器操作」時才需要，改工作流走 API 更快：

```powershell
$env:PATH += ";C:\Program Files (x86)\Google\Cloud SDK\google-cloud-sdk\bin"
gcloud compute ssh {SSH_USER}@{VM_NAME} --zone={ZONE} --project={GCP_PROJECT} `
  --ssh-flag="-L 5678:localhost:5678" --ssh-flag="-N"
```

**必須用 `--ssh-flag=`**。寫成 `-- -L 5678:localhost:5678 -N` 會失敗（`unrecognized arguments`）——
Windows 版 gcloud 會把 `--` 之後的參數擺到主機名**後面**，putty 收不到。用 `--dry-run` 可比對實際產生的指令。

會開一個 **PuTTY 視窗**（Windows 版 gcloud 走 `putty.exe` + `.ppk`），視窗留著別關 = tunnel 活著
→ 瀏覽器進 `http://localhost:5678`，用完關視窗。
n8n 未設 `WEBHOOK_URL`／`N8N_EDITOR_BASE_URL`，OAuth 回呼固定是
`http://localhost:5678/rest/oauth2-credential/callback` —— 走這個 tunnel 剛好對得上，**重新授權 Google 憑證要用這條路**。

---

## 本機開發環境

- **`n8n`** (`n8nio/n8n:latest`) — port 5678（本機 compose；正式環境不看這支）
- **網路監控** — Windows 原生 Node.js（`bridge/network-monitor.js`），工作排程器開機自動啟動

**Network**: `web_shared_network`（bridge）
**Volume**: `n8n_data` → 固定名稱 `n8n_n8n_data`

---

## 工作流清單

**以下 ID 是 GCP 正式環境的**（本機 n8n 的 ID 不同，別混用）。狀態為 2026-09-01 實查。

> ⚠️ **時區陷阱**：容器全域是 `GENERIC_TIMEZONE=Asia/Taipei`，但 `GitHub開源週榜`、`GitHub Trending 週報`
> 這兩支的 workflow `settings.timezone` 被設成 **UTC**，cron 要按 UTC 讀（`0 23 * * *` = 台北隔天 07:00）。
> 執行記錄的 `startedAt` 也是 UTC。看排程時間前先確認該工作流的 `settings.timezone`。

| 工作流 | GCP ID | 狀態 | 觸發 | 說明 |
|---|---|---|---|---|
| GitHub開源週榜 | `x5twCnGc5DpXfhnW` | ON | Schedule `0 23 * * 0` **UTC → 台北每週一 07:00**＋webhook `discord-news`／`trigger-news` | 2026-11-08 由「AI新聞推送」原地改成。抓 `github.com/trending?since=weekly` HTML → `解析週榜` 依「stars this week」重排取前 5 → Gemini 寫中文短描述（Groq 備援）→ Discord bot_ai新知，接著 `組合Notion區塊` → `寫入Notion`（PATCH `/v1/blocks/{NOTION_PAGE}/children`，每週附加一段到同一頁最下面）。12 nodes。GitHub 無 Trending API，**頁面改版會讓解析丟錯**（`解析週榜` 抓不到會 throw） |
| 天氣推送 | `1KbN58GwzdixUUQB` | ON | Schedule `0 7 * * *` | 推送天氣至 Discord bot通知（已改排程，不再是 `weather-push` webhook） |
| GitHub Trending 週報 | `LxwVTKy2YIt80LP1` | **OFF** | Schedule `0 23 * * 1` **UTC → 台北週二 07:00**＋webhook `trigger-weekly` | 原名「MCP Server 週報」→ Gemini 評選 → Discord bot_ai新知。2026-11-10 停用，由 GitHub開源週榜 取代（`!週報` 打的 `trigger-weekly` 因此失效） |
| Discord 指令調度器 | `XEX5TLxo9hIgzsG7` | ON | Discord Trigger 即時監聽（community node） | 頻道 `{DISCORD_CHANNEL_CMD}`／`{DISCORD_CHANNEL_CMD2}`，指令 `!news`／`!週報`／`!help` |
| 工作流錯誤通知 | `SOGi5kaJ0KdLu9Mw` | ON | Error Trigger | **實際上是壞的**：`Send Error Email` 節點的 Gmail credential 需重新授權，8/31 兩次觸發都 error → 出事沒人知道 |
| 網路監控 | `cPGAOxwlki9pB88x` | **OFF** | webhook `network-recovered`／`network-down` | 本機 Node.js 監控觸發；搬 GCP 後停用 |
| Reddit AI 每日精選 | `24mEFTyo3IjuNmui` | **OFF** | Schedule `0 9 * * *` | Reddit 封鎖 GCP 機房 IP（RSS/JSON 都不可靠）→ 停用，要救只能改 Reddit OAuth |
| Discord BOT 訊息歸檔 | `vw9JeSf4Juu2kIQy` | **OFF** | Manual Trigger | 手動執行 |

---

## Discord Credentials

| 名稱 | ID | 用途 |
|---|---|---|
| bot_ai新知 | `lrmdeEtQUhigUA6Q` | GitHub開源週榜、GitHub Trending 週報 |
| bot通知 | `jZOFvBc02V5SyGwf` | 天氣推送、網路監控 |

## Notion

- Credential「Notion 週報用」`notionApi`，ID `{NOTION_CRED}`，限定網域 `api.notion.com`；金鑰與兩個編號的實際值都在本機 `.env`（`NOTION_TOKEN`／`NOTION_CRED_ID`／`NOTION_PAGE_ID`）
- `flows/GitHub開源週榜.json` 同步時要把實際編號換回 `{NOTION_PAGE}`／`{NOTION_CRED}` 再存
- 週榜頁 `{NOTION_PAGE}` 必須在 Notion 的 Connections 加入整合「週報用」，否則 API 回 404 `object_not_found`

---

## GitHub開源週榜（原 AI新聞推送）— Gemini 設定

- **不使用** bridge server（已改直接呼叫 REST API）
- **Endpoint**: `POST https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent`
- **Credential**: `googlePalmApi`，ID `Xw882n6J03q5FPQI`（Google Gemini(PaLM) Api account）
- **Response 解析**: `$json.candidates?.[0]?.content?.parts?.[0]?.text`
- **503 容錯**（2026-09-30 起；此前 9/24–9/30 有 5/7 次因 Gemini 503 失敗）：`Gemini摘要` 開 Retry On Fail（5 次／5 秒），
  仍失敗就走 error output → `Groq備援`（Groq 的 OpenAI 相容 API，模型 `openai/gpt-oss-120b`，credential「Groq API」Header Auth、
  限定網域 `api.groq.com`）→ `轉成Gemini格式`（把回應轉成上面的 Gemini 格式）→ 接回 `組合Discord訊息`（prompt 來自 `$('解析週榜')`；AI 全掛時訊息改用 GitHub 英文原說明）。
  Groq 模型會被下架（`llama-3.3-70b-versatile` 已 404），若備援 404 先查 `GET https://api.groq.com/openai/v1/models`。
  **備援分支尚未實際觸發過**（需 Gemini 真的失敗才會走到）。

---

## n8n API 關鍵規則（踩坑整理）

1. **settings 必須在 POST/CREATE body 裡**，POST 後 PUT 不會更新 activeVersion
2. **webhookId** 要放 node 頂層（非 parameters 裡），否則 webhook 不會註冊
3. **重用已刪除的 webhook path** → 舊 DB entry → 404；改用新 path
4. **`settings.executionOrder: "v1"`** 必填，否則 worker 崩潰（finished:false）
5. **更新工作流正確流程**: 先 deactivate → PUT → activate（不可跳過 deactivate）
6. **Credential 不能 PUT**，需 DELETE + POST 重建
7. **MCP `activate_workflow`** 有 415 bug，改用 curl 啟動

---

## 常用指令

先跑〈GCP 正式環境〉那兩行 export，然後：

```bash
GC="gcloud compute ssh {SSH_USER}@{VM_NAME} --zone={ZONE} --project={GCP_PROJECT}"
KEY=$(grep -m1 N8N_API_KEY .env | cut -d= -f2- | tr -d '\r"' | xargs)

# 查工作流 / 執行記錄（唯讀，不會被擋）
$GC --command="curl -s 'http://localhost:5678/api/v1/workflows?limit=50' -H 'X-N8N-API-KEY: $KEY'" > wf.json
$GC --command="curl -s 'http://localhost:5678/api/v1/executions?limit=5' -H 'X-N8N-API-KEY: $KEY'"

# 看容器 log
$GC --command="sudo docker logs --tail=50 n8n"

# 改工作流：本機寫 patch.py（GET→改→deactivate→PUT→activate）→ 上去跑
gcloud compute scp d:/tmp/patch.py {VM_NAME}:/tmp/ --zone={ZONE} --project={GCP_PROJECT}
$GC --command="N8N_KEY='$KEY' python3 /tmp/patch.py"

# 驗外部來源是否被 GCP 機房 IP 擋（RSS/API 抓不到時第一個查這個）
$GC --command="curl -sL -o /tmp/f.xml -w 'HTTP %{http_code} %{size_download}B\n' --max-time 20 '<URL>'; grep -c '<item' /tmp/f.xml"
```

本機開發環境（非正式）：`docker compose up -d` ／ `docker compose logs -f n8n` ／ `docker compose pull && docker compose up -d`

**PUT body 的 `settings` 只能帶白名單欄位**，多傳任何一個就 400：
`saveExecutionProgress` `saveManualExecutions` `saveDataErrorExecution` `saveDataSuccessExecution`
`executionTimeout` `timezone` `callerPolicy` `executionOrder` `errorWorkflow`

---

## flows/ 同步說明

`flows/` 為手動備份，改完工作流要從 **GCP** GET 回來覆寫（production 是唯一真實來源）。

- 只保留備份既有的欄位：`name` / `nodes` / `connections` / `settings` / `pinData`，
  **不要**把 `versionId`、`updatedAt`、`activeVersion`、`shared` 等 API 回傳雜訊寫進去
- 本機備份可能與 production 漂移（例：AI新聞推送 production 有個名稱亂碼的
  `Webhook ????` 節點，舊備份沒有）→ **改工作流一律 GET-then-patch，不要拿本機 JSON 整包蓋上去**

---

## MCP Tools 設定

> ⚠️ **搬到 GCP 後，這兩個 MCP Server 都碰不到正式環境**：它們指向 `localhost:5678`（本機沒跑），
> 且 `n8n-mcp` 內建 SSRF 防護會拒絕 localhost，**開 SSH tunnel 也沒用**。
> 操作正式環境一律走〈常用指令〉的 gcloud 路線；`n8n-mcp` 只當節點文件／模板知識庫用。

`.mcp.json` 包含兩個互補的 n8n MCP Server：

| Server 名稱 | 套件 | 定位 | 主要工具 |
| --- | --- | --- | --- |
| `n8n` | `@leonardsellem/n8n-mcp-server` v0.1.8 | **操作** n8n 實例 | `get_workflow` `create_workflow` `list_executions` `activate_workflow` |
| `n8n-mcp` | `n8n-mcp` v2.35.5（czlonkowski） | **知識庫**（節點文件 + 模板） | `search_nodes` `get_node` `validate_workflow` `search_templates` |

安裝步驟與 n8n-skills 清單 → [INSTALL.md](INSTALL.md) 的〈Part 6：MCP Tools〉（一次性建置，不在這裡佔版面）。

## 程式碼註解規範

寫或改任何註解前先過這 9 條（本專案另有更嚴規定時以其為準）：

1. **只寫「為什麼」**：看程式碼就懂的「做了什麼」不寫（例：`// 計算總和`）；值得寫的是原因，例如為何轉成高精度型別、為何保留看似沒用的欄位。
2. **位置貼著說明對象**：註解放在它所說明的程式碼前一行；函式上方只描述整個函式，函式內某段邏輯的說明放在那段前面。
3. **不寫變更史**：不寫「從 A 改成 B」「新增規則」，這屬於 commit 訊息或 PR 說明。
4. **不寫誰會呼叫我**：被呼叫端不描述呼叫端的場景，真要說寫在呼叫端。
5. **用語與程式碼一致**：註解的名詞要對得上程式碼命名，不引入程式碼沒有的術語。
6. **句子要通順**：寫完重讀，語意不清就重寫。
7. **先想讀者會問什麼**：不寫會引起疑問卻不解釋的註解（例：「這個類別沒用到」卻沒說為何留著）。
8. **同一件事只寫一處**：呼叫端與被呼叫端擇一；規格優先用測試案例明文化。
9. **註解不越層**：模型／領域層不寫畫面或控制器的細節，除非非這樣不可。

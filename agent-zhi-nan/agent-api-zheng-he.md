---
description: 本章說明如何讓外部系統呼叫 Agent，並完成權限檢查、對話延續、附件處理、資料管理與異常排除。內容以實際操作任務排列，適用於系統整合、開發與應用維運人員。
---

# Agent API 整合

本手冊提供 Agent API 的完整串接流程，協助外部系統透過 OpenAI 相容 API 呼叫 Agent、延續對話、傳送檔案，以及查詢或管理對話紀錄。

本手冊適合以下讀者：

* 需要將 Agent 整合至既有產品或企業系統的開發人員
* 負責 API 串接測試、驗收與維運的人員
* 需要確認 Agent 權限、檔案與對話資料處理方式的系統管理員

如果是第一次串接，建議先依照「快速開始」完成一筆最小請求，再依實際需求加入續聊、檔案與錯誤重試機制。

> 本手冊中的 `assistant id` 即為產品中的 Agent ID；`thread_id` 則對應系統內部的 session。

## 開始前的準備

### 準備串接資訊

開始前，請先向系統管理員取得以下資訊：

| 項目       | 說明                | 範例               |
| -------- | ----------------- | ---------------- |
| 系統主機位址   | Agent API 所在的部署環境 | `https://{host}` |
| API Key  | 呼叫 API 時使用的存取憑證   | `ask_xxx`        |
| Agent ID | 要呼叫的 Agent 識別碼    | `xxx`            |
| 使用者 ID   | 代指定使用者呼叫時使用       | `user-001`       |

請妥善保管 API Key，不要將它寫入前端程式碼、公開文件或公開的程式碼儲存庫。

### 確認 Base URL

本手冊以 `/v1` 表示 OpenAI 相容 API 的路徑前綴。實際呼叫網址通常為：

```
https://{host}/openai/v1
```

例如 Chat Completions 的完整路徑為：

```
https://{host}/openai/v1/chat/completions
```

實際完整路徑仍應以部署環境提供的設定為準。

### 認證方式

所有 `/v1/*` 端點皆使用 Bearer Token。請在 Request Header 中加入：

```http
Authorization: Bearer <api_key_plain>
```

常見認證錯誤如下：

| HTTP 狀態碼 | 錯誤代碼                     | 原因                                           |
| -------- | ------------------------ | -------------------------------------------- |
| 401      | `invalid_header`         | 缺少 `Authorization` Header，或格式不是 Bearer Token |
| 401      | `invalid_api_key`        | API Key 無效                                   |
| 401      | `api_key_expired`        | API Key 已過期                                  |
| 403      | `api_key_disabled`       | API Key 已停用                                  |
| 429      | `too_many_auth_failures` | 同一來源驗證失敗次數過多，請依 `Retry-After` 等待後再試          |

### 支援的 API

<table data-search="false"><thead><tr><th>功能</th><th>Method</th><th>Endpoint</th></tr></thead><tbody><tr><td>檢查 Agent 使用權限</td><td>GET</td><td><code>/api/public/assistant/permissions/check</code></td></tr><tr><td>檢查 Agent 的設定</td><td>GET</td><td><code>/v1/models/{model}/health</code></td></tr><tr><td>呼叫 Agent</td><td>POST</td><td><code>/v1/chat/completions</code></td></tr><tr><td>查詢對話清單</td><td>GET</td><td><code>/v1/threads</code></td></tr><tr><td>查詢對話訊息</td><td>GET</td><td><code>/v1/threads/{thread_id}/messages</code></td></tr><tr><td>查詢對話的每次呼叫</td><td>GET</td><td><code>/v1/threads/{thread_id}/runs</code></td></tr><tr><td>查詢單次呼叫的 Token 用量</td><td>GET</td><td><code>/v1/threads/{thread_id}/runs/{run_id}</code></td></tr><tr><td>刪除對話</td><td>DELETE</td><td><code>/v1/threads/{thread_id}</code></td></tr><tr><td>上傳檔案</td><td>POST</td><td><code>/v1/files</code></td></tr><tr><td>查詢檔案清單</td><td>GET</td><td><code>/v1/files</code></td></tr><tr><td>查詢單一檔案</td><td>GET</td><td><code>/v1/files/{file_id}</code></td></tr><tr><td>刪除檔案</td><td>DELETE</td><td><code>/v1/files/{file_id}</code></td></tr></tbody></table>

## 快速開始：完成第一次 Agent 對話

第一次串接時，建議依序完成以下三個步驟：

1. 確認 API Key、Agent ID 與使用權限
2. 傳送一筆最小化的 Chat Completions 請求
3. 確認回應內容，並保存 `thread_id`

### 檢查使用者是否有 Agent 權限

如果外部系統是代替某位實際使用者呼叫 Agent，建議先檢查該使用者是否具有 Agent 使用權限。

Endpoint：

```http
GET /api/public/assistant/permissions/check
```

Query Parameters：

| 參數            | 必填 | 說明       |
| ------------- | -- | -------- |
| `userId`      | 是  | 使用者 ID   |
| `assistantId` | 是  | Agent ID |

請求範例：

```
https://{host}/api/public/assistant/permissions/check?userId=user-001&assistantId=xxx
```

有權限時，`hasPermission` 會回傳 `true`：

```json
{
  "resultSet": {
    "hasPermission": true,
    "acl": ["READ"],
    "message": "Permission granted."
  }
}
```

沒有權限時，`hasPermission` 會回傳 `false`：

```json
{
  "resultSet": {
    "hasPermission": false,
    "acl": [],
    "message": "Permission denied."
  }
}
```

目前若缺少 `userId` 或 `assistantId`，系統仍可能回傳 HTTP 200，但內容會顯示無權限：

```json
{
  "resultSet": {
    "hasPermission": false,
    "acl": [],
    "message": "Missing userId or assistantId."
  }
}
```

因此，請以 `resultSet.hasPermission` 判斷是否可繼續呼叫，不要只判斷 HTTP 狀態碼。

### 傳送第一筆訊息

Endpoint：

```http
POST /v1/chat/completions
```

Headers：

```http
Content-Type: application/json
Authorization: Bearer <api_key_plain>
```

最小可用請求：

```bash
curl -X POST "https://{host}/openai/v1/chat/completions" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ask_xxx" \
  -d '{
    "model": "xxx",
    "messages": [
      {
        "role": "user",
        "content": "你好"
      }
    ],
    "stream": false
  }'
```

在此 API 中，`model` 代表要呼叫的 Agent ID。可使用以下兩種格式：

```
xxx
assistant:xxx
```

建議直接使用未加前綴的 Agent ID：

```json
{
  "model": "xxx"
}
```

### 確認回應並保存 thread\_id

成功時，系統會回傳 Agent 的回答與本次對話的 `thread_id`：

```json
{
  "id": "chatcmpl-xxx",
  "object": "chat.completion",
  "created": 1710000000,
  "model": "xxx",
  "thread_id": "thread-abc123",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "..."
      },
      "text": "...",
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 123,
    "completion_tokens": 45,
    "total_tokens": 168
  }
}
```

串接時請確認：

* `choices[0].message.content` 是否有 Agent 回答
* `thread_id` 是否成功回傳
* 若後續需要延續對話，是否已保存本次 `thread_id`

建議直接保存 API 回傳的 `thread_id` 原值，不需移除或自行增加 `thread-` 前綴。

## 傳送訊息與延續對話

### Messages 的基本格式

`messages` 為訊息陣列，最基本的文字訊息格式如下：

```json
{
  "role": "user",
  "content": "請幫我摘要這份文件"
}
```

`content` 也可以使用陣列格式：

```json
{
  "role": "user",
  "content": [
    {
      "type": "text",
      "text": "請分析附件內容"
    }
  ]
}
```

系統支援的 `content` 格式包括：

* 字串：系統會轉為單一 `text` 內容
* 陣列：可同時放入文字與檔案
* 物件：系統會轉為單一元素陣列處理

### 訊息處理方式

目前系統會以最後一則 `role` 為 `user` 的訊息作為主要文字輸入。

如果該則 `content` 為陣列，系統會將所有 `type` 為 `text` 的片段以換行串接。較早的訊息不會完整重建成 Agent 內部的 workflow 歷史。

因此，串接時應遵循以下原則：

* 將本次真正要 Agent 回答的問題放在最後一則 user message
* 需要延續上下文時，使用同一個 `thread_id`
* 不要只靠重新傳送完整的歷史 messages 來延續對話

### 延續同一串對話

第一次呼叫成功後，將回應中的 `thread_id` 帶入下一次請求：

```json
{
  "model": "xxx",
  "thread_id": "thread-abc123",
  "messages": [
    {
      "role": "user",
      "content": "接著把上一題改成表格"
    }
  ]
}
```

`thread_id` 支援以下格式：

```
thread-<sessionId>
<sessionId>
```

為避免格式轉換錯誤，建議直接使用前一次 API 回傳的原值。帶入不屬於目前 API Key 的 `thread_id` 時，會回傳 404 `thread_not_found`。

### 代指定使用者執行

API Key 的「權限歸屬」與「Token 用量歸屬」（在 Agent 的「整合」頁設定）決定請求中要帶哪些欄位，詳見 [整合 - Agent API](zheng-he.md#agent-api)：

| 設定         | 選「依建立者」                 | 選「依使用者」                                              |
| ---------- | ----------------------- | ---------------------------------------------------- |
| 權限歸屬       | 套用 API Key 建立者的權限，不需帶欄位 | 必須在 `metadata.permission_user_id` 帶入使用者，系統以該使用者的權限執行 |
| Token 用量歸屬 | 用量算在 API Key 建立者身上      | 必須在 `metadata.usage_user_id` 帶入使用者，用量算在該使用者身上        |

```json
{
  "metadata": {
    "permission_user_id": "user-001",
    "usage_user_id": "user-001"
  }
}
```

* 欄位可以填使用者 ID 或帳號，最多 64 個字元。
* 設定為「依使用者」卻沒有帶對應欄位時，會回傳 400 `permission_user_id_required` 或 `usage_user_id_required`。
* `permission_user_id` 沒有這個 Agent 的使用權限時，會回傳 403 `assistant_permission_denied`。
* `usage_user_id` 必須是 `permission_user_id` 同一人、API Key 建立者，或有這個 Agent 使用權限的使用者，否則會回傳 403 `usage_user_not_allowed`。
* 帶入使用者前，建議先呼叫權限檢查 API，確認該使用者具有指定 Agent 的使用權限。

> 注意：舊版的 `metadata.user_id` 只有升級前建立的 API Key 還能使用，會同時當作權限與用量的使用者；新建立的 API Key 會忽略這個欄位，請改用 `permission_user_id` 與 `usage_user_id`。

### 帶入自訂的值給 MCP 工具 <a href="#dai-ru-zi-ding-de-zhi" id="dai-ru-zi-ding-de-zhi"></a>

Agent 的 MCP 工具需要外部系統才知道的值時（例如員工編號、門市代碼），可以在呼叫時一起帶入，由系統交給工具使用，不需要寫在訊息內容裡。

在 Request Header 加上選填的 `X-Copilot-Host-Headers`，內容是一個 JSON 物件，並以 base64url 編碼：

```
原始內容：{"EmpNo":"1001"}
編碼後：  eyJFbXBObyI6IjEwMDEifQ
```

```http
Authorization: Bearer <api_key_plain>
Content-Type: application/json
X-Copilot-Host-Headers: eyJFbXBObyI6IjEwMDEifQ
```

接著，管理員要在 MCP 的標頭或 Agent 的工具參數中，用 `${{system}.{header}.{EmpNo}}` 取用這個值，詳見 [MCP - 在參數與標頭中使用變數](../neng-li-zhi-nan/mcp.md#zai-can-shu-yu-biao-tou-zhong-shi-yong-bian-shu)。

| 項目   | 限制                                       |
| ---- | ---------------------------------------- |
| 整個標頭 | 編碼後最多 4096 bytes                         |
| 名稱   | 以英文字母開頭，只能使用英文字母、數字與底線，最多 64 個字元；最多 32 個 |
| 值    | 必須是字串，最多 3000 個字元                        |

* `stream=true`、`stream=false` 與 Webhook 都可以使用。
* 格式不符合限制時，會回傳 400 `invalid_host_headers`，Agent 不會執行。
* 名稱 `AisUserToken` 由系統保留，帶入後會略過，不會交給工具。

> 注意：這些值由呼叫端自行提供，AI Studio 不會驗證內容是否正確，不能單獨用來證明使用者的身分。

### 標記使用者

在訊息內容中寫入 `<@使用者 ID>`，可以標記 AI Studio 的使用者：

```json
{
  "role": "user",
  "content": "請整理這份報告，完成後通知 <@3f1c2a4e-1b2c-4d5e-8f90-123456789abc>"
}
```

* Agent 看到的是 `@使用者名稱`，並可以通知被標記的人。
* 使用者 ID 必須是 UUID 格式；其他格式（例如從 Slack 轉貼的 `<@U123ABC>`）會原樣保留，不會當成標記。
* 一則訊息最多標記 20 人。
* 找不到這位使用者或帳號已停用時，文字會改成 `@unknown-user`，對話照常進行，只是這個人不會收到通知。

## 將檔案交給 Agent

可使用以下兩種方式將檔案傳給 Agent：

| 方式                         | 適合情境                     |
| -------------------------- | ------------------------ |
| 先上傳檔案，再以 `file_id` 引用      | 同一檔案會重複使用，或需要另外管理檔案      |
| 在 Chat 請求中直接傳送 `file_data` | 檔案只使用一次，且外部系統已能產生 Base64 |

### 方式一

#### 先上傳檔案

Endpoint：

```http
POST /v1/files
```

Content-Type：

```http
multipart/form-data
```

Form Fields：

| 欄位        | 型別      | 必填 | 預設值          | 說明     |
| --------- | ------- | -- | ------------ | ------ |
| `file`    | file    | 是  | -            | 要上傳的檔案 |
| `purpose` | string  | 否  | `assistants` | 檔案用途   |
| `is_temp` | boolean | 否  | `false`      | 是否為暫存檔 |

請求範例：

```bash
curl -X POST "https://{host}/openai/v1/files" \
  -H "Authorization: Bearer ask_xxx" \
  -F "file=@demo.pdf" \
  -F "purpose=assistants" \
  -F "is_temp=false"
```

成功回應：

```json
{
  "id": "file-abc123",
  "object": "file",
  "bytes": 123,
  "created_at": 1735280000,
  "filename": "demo.pdf",
  "purpose": "assistants",
  "status": "uploaded"
}
```

檔案上傳後，系統會建立 API Key 與檔案的綁定關係。請保存回應中的 `id`，供後續 Chat 請求使用。

#### 在 Chat 中引用既有 file\_id

將文字與檔案放入同一個 `content` 陣列：

```json
{
  "model": "xxx",
  "messages": [
    {
      "role": "user",
      "content": [
        {
          "type": "text",
          "text": "請摘要附件"
        },
        {
          "type": "file",
          "file": {
            "filename": "demo.pdf",
            "file_id": "file-abc123"
          }
        }
      ]
    }
  ]
}
```

`file_id` 支援 `file-xxx` 與未加 `file-` 前綴的格式。建議直接使用檔案上傳 API 回傳的原值。

### 方式二

#### 直接傳送 file\_data

`file_data` 可使用 Base64 或 data URI：

```json
{
  "model": "xxx",
  "messages": [
    {
      "role": "user",
      "content": [
        {
          "type": "text",
          "text": "請分析這份文件"
        },
        {
          "type": "file",
          "file": {
            "filename": "demo.txt",
            "file_data": "data:text/plain;base64,SGVsbG8="
          }
        }
      ]
    }
  ]
}
```

若使用 data URI，系統會擷取 `base64,` 後方的字串並進行解碼。解碼成功後，檔案會沿用既有上傳流程，並建立 API Key 與檔案的綁定關係。

### 檔案權限與安全限制

系統在將檔案送入 Agent workflow 前，會確認檔案是否與本次使用的 API Key 綁定。

只有通過檢查的檔案會被送入 workflow；若所有檔案都未通過檢查，最後送出的 `fileIds` 會是 `null`。

如果查詢的檔案不存在，或檔案不屬於目前的 API Key，系統會回傳 404：

```json
{
  "error": {
    "message": "File not found.",
    "type": "invalid_request_error",
    "code": "not_found"
  }
}
```

## 管理檔案

### 查詢檔案清單

```http
GET /v1/files
```

回應格式：

```json
{
  "object": "list",
  "data": []
}
```

### 查詢單一檔案

```http
GET /v1/files/{file_id}
```

`file_id` 支援以下格式：

```
file-<id>
<id>
```

### 刪除檔案

```http
DELETE /v1/files/{file_id}
```

成功回應：

```json
{
  "id": "file-abc123",
  "object": "file",
  "deleted": true
}
```

刪除檔案前，請先確認是否有其他流程或外部系統仍在共用該檔案，以免影響既有功能。

## 查詢與管理對話

### 查詢對話清單

Endpoint：

```http
GET /v1/threads
```

Query Parameters：

| 參數      | 型別      | 預設值    | 說明   |
| ------- | ------- | ------ | ---- |
| `limit` | integer | 50     | 回傳筆數 |
| `order` | string  | `desc` | 排序方向 |

回應範例：

```json
{
  "object": "list",
  "data": [
    {
      "id": "thread-<sessionId>",
      "object": "thread",
      "created_at": 1735280000,
      "metadata": {},
      "tool_resources": {}
    }
  ]
}
```

> 目前 `order` 參數尚未實際改變排序結果，串接端不應只依賴此參數決定資料順序。

### 查詢對話訊息

Endpoint：

```http
GET /v1/threads/{thread_id}/messages
```

Query Parameters：

| 參數       | 型別      | 預設值   | 說明            |
| -------- | ------- | ----- | ------------- |
| `order`  | string  | `asc` | 排序方向          |
| `limit`  | integer | 50    | 回傳筆數          |
| `after`  | string  | -     | 保留相容，目前尚未實際生效 |
| `before` | string  | -     | 保留相容，目前尚未實際生效 |

回應範例：

```json
{
  "object": "list",
  "data": [
    {
      "id": "<messageId>",
      "object": "thread.message",
      "created_at": 1735280000,
      "role": "user",
      "content": [
        {
          "type": "text",
          "text": {
            "value": "..."
          }
        }
      ],
      "thread_id": "thread-<sessionId>"
    }
  ]
}
```

### 查詢單次呼叫的 Token 用量

查詢某一次呼叫用了多少 Token。請用建立這段對話的同一把 API Key 查詢，`run_id` 填當次回應的 `id`（`chatcmpl-...`）：

```http
GET /v1/threads/{thread_id}/runs/{run_id}
```

回應範例：

```json
{
  "id": "run-xxx",
  "object": "thread.run",
  "created_at": 1735280000,
  "thread_id": "thread-<sessionId>",
  "assistant_id": "xxx",
  "status": "completed",
  "usage": {
    "prompt_tokens": 123,
    "completion_tokens": 45,
    "total_tokens": 168,
    "settle_state": "FINAL"
  }
}
```

`settle_state` 是用量的結算狀態：

| `settle_state` | 代表什麼          | 怎麼處理                                     |
| -------------- | ------------- | ---------------------------------------- |
| `RUNNING`      | 還在執行，或在等待真人回覆 | 稍後再查；`status` 是 `requires_action` 時請停止查詢 |
| `SETTLING`     | 已經結束，還有用量沒算完  | 稍後再查                                     |
| `VERIFYING`    | 已經有數字，可能還會校正  | 稍後再查                                     |
| `FINAL`        | 已經確定          | 直接採用                                     |

* 用量是這次呼叫中這個 Agent 所有模型呼叫的合計，不包含子 Agent 的用量，以及回答後整理個人記憶的用量。
* 出現 `"incomplete": true` 時，代表有部分用量查不到，實際用量會比顯示的多。
* `usage` 是 `null` 時，代表暫時讀不到，請稍後再查。
* 建議第一次隔 10 秒再查，之後每 30 秒查一次，約 6 分鐘後停止。查詢有每分鐘的次數上限，收到 429 時請依 `Retry-After` 等待。
* 執行失敗或取消時，建議結束 1 分鐘後再查，數字比較準確。
* 要一次看整段對話的每次呼叫，請使用 `GET /v1/threads/{thread_id}/runs`，每一筆都會附上用量。非串流呼叫失敗時，錯誤回應不含 `id`，也可以用這個方式查。
* 找不到這次呼叫時，會回傳 404 `run_not_found`。

### 刪除對話

```http
DELETE /v1/threads/{thread_id}
```

成功回應：

```json
{
  "deleted": true,
  "thread_id": "thread-<sessionId>"
}
```

## 串流回應

在 Request Body 設定 `"stream": true`，回應會改以 SSE（`text/event-stream`）逐段傳送，適合需要邊產生邊顯示回答的畫面：

```json
{
  "model": "xxx",
  "messages": [
    {
      "role": "user",
      "content": "你好"
    }
  ],
  "stream": true
}
```

每一段的格式與 OpenAI 的串流回應相同，`object` 為 `chat.completion.chunk`，新產生的文字放在 `choices[0].delta.content`，並附上 `thread_id`。全部傳送完畢後，最後會送出 `data: [DONE]`：

```
data: {"id":"chatcmpl-xxx","object":"chat.completion.chunk","created":1710000000,"model":"xxx","thread_id":"thread-abc123","choices":[{"index":0,"delta":{"content":"你"},"finish_reason":null}]}

data: [DONE]
```

* 部分 Agent 無法逐字輸出時，可能會一次送出完整回答。
* 串流期間，系統每秒會送出一行 `:ping` 保持連線。這是 SSE 的註解行，不是回答內容，解析時略過即可。
* 串流中發生錯誤時，錯誤內容也會以 SSE 傳送，並同樣以 `data: [DONE]` 結尾。
* 串流暫時無法使用時，會回傳 503 `streaming_unavailable`，可改用 `"stream": false`。

### 取得串流的 Token 用量

串流回應預設不帶 Token 用量。需要時，在 Request Body 加上 `stream_options`：

```json
{
  "model": "xxx",
  "messages": [
    {
      "role": "user",
      "content": "你好"
    }
  ],
  "stream": true,
  "stream_options": {
    "include_usage": true
  }
}
```

正常完成時，`data: [DONE]` 之前會多送一筆用量，它的 `choices` 是空陣列：

```
data: {"id":"chatcmpl-xxx","object":"chat.completion.chunk","created":1710000000,"model":"xxx","thread_id":"thread-abc123","choices":[],"usage":{"prompt_tokens":123,"completion_tokens":45,"total_tokens":168,"settle_state":"SETTLING"}}

data: [DONE]
```

* 程式如果直接讀取 `choices[0]`，請先確認 `choices` 不是空的，避免在這一筆出錯。
* 執行失敗、逾時或取消時，不會送出這一筆。請保存回應中的 `thread_id` 與 `id`，事後再查詢。
* `settle_state` 不是 `FINAL` 時，數字還可能改變。查詢方式與狀態說明詳見上方「查詢單次呼叫的 Token 用量」。

### 等待上限

| 模式             | 預設上限   | 可調整範圍      | 逾時時                     |
| -------------- | ------ | ---------- | ----------------------- |
| `stream=false` | 600 秒  | 600～1500 秒 | 回傳 504 `timeout`        |
| `stream=true`  | 1800 秒 | 60～1800 秒  | 以 `stream_timeout` 結束串流 |

上限由系統管理員在 **系統設定 → 配置** 的「Agent API 併發與逾時」調整。

> 注意：`stream=false` 逾時後，Agent 仍會在背景繼續執行。此時重試會讓同一件事再執行一次；預期執行時間較長的 Agent，建議改用 `stream=true`。

## Agent 健康檢查

呼叫 Agent 前，可以先確認它的設定有沒有問題，並一次拿到全部原因，不用等對話失敗才發現。例如外部系統定期檢查，Agent 使用的模型被停用時，就能先通知管理員處理。

```http
GET /v1/models/{model}/health
```

`{model}` 填入 Agent ID，和呼叫 Agent 時的 `model` 相同。請使用這個 Agent 的 API Key 呼叫，不需要帶其他參數：

```bash
curl -X GET "https://{host}/openai/v1/models/xxx/health" \
  -H "Authorization: Bearer ask_xxx"
```

有問題時的回應範例如下。沒有問題時，`healthy` 會是 `true`，`reasons` 是空陣列：

```json
{
  "object": "agent.health",
  "model": "xxx",
  "healthy": false,
  "reasons": [
    {
      "code": "model_disabled",
      "message": "The model 'gpt-4.1' used by workflow node 'LLM-1' is disabled.",
      "target": "workflow_node",
      "node_id": "llm-xxx",
      "node_name": "LLM-1",
      "model_name": "gpt-4.1"
    }
  ],
  "checked_at": 1798156800
}
```

| 欄位                                        | 說明                                                                                                                 |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| `healthy`                                 | 沒有找到問題時是 `true`                                                                                                    |
| `reasons[].code`                          | 原因代碼，請用這個欄位判斷，見下表                                                                                                  |
| `reasons[].message`                       | 給人看的英文說明，內容可能調整，請不要用來判斷                                                                                            |
| `reasons[].target`                        | 問題的位置：`agent`（Agent 本身或對話模型）、`workflow_node`（工作流程節點）、`rerank`（知識庫重排序）、`query_expansion`（知識庫查詢擴展）或 `guardrails`（護欄） |
| `reasons[].node_id`、`reasons[].node_name` | 有問題的工作流程節點                                                                                                         |
| `reasons[].model_name`                    | 有問題的模型                                                                                                             |
| `checked_at`                              | 檢查時間，Unix 時間戳（秒）                                                                                                   |

| `code`                         | 原因                     | 建議處理方式                  |
| ------------------------------ | ---------------------- | ----------------------- |
| `assistant_disabled`           | Agent 已停用或不存在          | 請 Agent 管理員啟用           |
| `model_disabled`               | 模型已停用                  | 啟用模型，或讓 Agent 改用其他模型    |
| `model_not_found`              | 模型已被刪除                 | 讓 Agent 改用其他模型          |
| `model_type_mismatch`          | 模型的類型不能用在這個位置          | 讓 Agent 改用其他模型          |
| `model_not_set`                | 必須選擇模型的地方沒有選           | 選擇模型                    |
| `model_not_ready`              | 模型還沒同步完成               | 稍後再查；一直沒有恢復時，請管理員檢查模型設定 |
| `default_model_unavailable`    | 沒有選模型，系統也沒有可用的預設模型     | 請管理員設定系統預設模型            |
| `workflow_unavailable`         | 工作流程無法執行，例如沒有開始節點      | 請 Agent 管理員修正工作流程       |
| `assistant_type_not_supported` | 這個類型的 Agent 不能用 API 呼叫 | 改用其他 Agent              |

* `healthy` 是 `true` 只代表設定沒有問題，不保證模型一定會回答。模型供應商中斷、供應商金鑰錯誤或額度用完，要實際呼叫才會知道。
* 檢查時不會執行 Agent，也不會呼叫模型，不會產生對話與 Token 用量。
* 不會檢查知識庫內容、MCP 與其他工具、子 Agent，以及使用者的權限。
* 呼叫次數有每分鐘上限，超過時會回傳 429。同一個 Agent 的結果建議保留約 1 分鐘，不要每次呼叫 Agent 前都查。
* API Key 不屬於這個 Agent 時，會回傳 401 `invalid_api_key`。請先修正 API Key 或 Agent ID，不要重試。
* 之後可能會增加新的 `code`。收到不認得的值時，請當成 Agent 無法使用。

## Rate Limit 與重試處理

### 查看剩餘呼叫額度

`POST /v1/chat/completions` 成功時，Response Header 通常會包含：

```
X-RateLimit-Limit-Requests
X-RateLimit-Remaining-Requests
X-RateLimit-Reset-Requests
```

呼叫超過限制時，系統會回傳 HTTP 429，並提供：

```
X-RateLimit-Limit-Requests
X-RateLimit-Remaining-Requests: 0
X-RateLimit-Reset-Requests
Retry-After
```

錯誤回應範例：

```json
{
  "error": {
    "message": "Rate limit exceeded. Please retry after <N> seconds.",
    "type": "rate_limit_error",
    "code": "rate_limit_exceeded"
  }
}
```

### 建議的重試原則

| 狀態碼     | 建議處理方式                                                                                                                                              |
| ------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| 401、403 | 不要自動重試；先檢查 API Key、Bearer 格式與停用狀態                                                                                                                   |
| 404     | 不要直接重試；先檢查 `thread_id`、`file_id` 與 API Key 的歸屬關係                                                                                                    |
| 422     | 不要直接重試；先修正缺少或格式錯誤的 Request Body                                                                                                                     |
| 429     | 依 `Retry-After` 等待後重試                                                                                                                               |
| 500     | `workflow_failed` 依錯誤內容的 `retryable` 判斷，`true` 才重試，詳見[判斷執行失敗的原因](agent-api-zheng-he.md#pan-duan-zhi-xing-shi-bai-de-yuan-yin)；其他錯誤視內容有限次數重試，並保留錯誤紀錄 |
| 503、504 | 採有限次數的延遲重試與 backoff                                                                                                                                 |

請避免無上限或立即連續重試，以免加重服務負載。若多次重試仍失敗，應停止本次流程，並記錄去除敏感資訊後的 Request 摘要、狀態碼、錯誤代碼與發生時間，供後續查詢。

### 判斷執行失敗的原因 <a href="#pan-duan-zhi-xing-shi-bai-de-yuan-yin" id="pan-duan-zhi-xing-shi-bai-de-yuan-yin"></a>

Agent 執行失敗時，會回傳 500 `workflow_failed`。錯誤內容中的 `reason` 說明失敗原因，`retryable` 說明重送有沒有機會成功：

```json
{
  "error": {
    "message": "...",
    "type": "server_error",
    "code": "workflow_failed",
    "reason": "model_overloaded",
    "retryable": true
  }
}
```

| `reason`              | `retryable` | 原因                  | 建議處理方式                      |
| --------------------- | ----------- | ------------------- | --------------------------- |
| `model_overloaded`    | `true`      | 模型或上游服務暫時無法使用       | 稍後重試                        |
| `rate_limited`        | `true`      | 模型供應商限流             | 稍後重試                        |
| `timeout`             | `true`      | 模型回應逾時              | 稍後重試                        |
| `output_truncated`    | `false`     | 回答超過長度上限，被截斷        | 請使用者縮小問題範圍，或請 Agent 管理員調整設定 |
| `input_too_long`      | `false`     | 輸入超過模型可接受的長度        | 請使用者縮短內容                    |
| `agent_misconfigured` | `false`     | Agent 使用的模型已停用或沒有設定 | 聯絡 Agent 管理員                |
| `content_blocked`     | `false`     | 內容被模型供應商的安全機制攔截     | 請使用者換個問法                    |
| `internal_error`      | `false`     | 其他無法分類的錯誤           | 保留錯誤紀錄，聯絡系統管理員              |

* 串流時，SSE 的錯誤內容也會帶這兩個欄位。
* 之後可能會增加新的 `reason`。收到不認得的值時，請當成 `internal_error` 處理，並以 `retryable` 決定要不要重試。
* 只有 `workflow_failed` 會帶這兩個欄位，其他錯誤請依狀態碼與 `code` 判斷。

## 常見錯誤與排除方式

<table data-search="false"><thead><tr><th>HTTP</th><th>type</th><th>code</th><th>原因與處理方向</th></tr></thead><tbody><tr><td>400</td><td><code>invalid_request_error</code></td><td><code>permission_user_id_required</code>、<code>usage_user_id_required</code></td><td>API Key 設定為「依使用者」，但請求沒有帶對應的 metadata 欄位</td></tr><tr><td>400</td><td><code>invalid_request_error</code></td><td><code>permission_user_id_invalid</code>、<code>usage_user_id_invalid</code></td><td>欄位超過 64 個字元</td></tr><tr><td>400</td><td><code>invalid_request_error</code></td><td><code>invalid_file_data</code></td><td><code>file_data</code> 無法解碼，請確認 Base64 或 data URI 格式</td></tr><tr><td>400</td><td><code>invalid_request_error</code></td><td><code>invalid_host_headers</code></td><td><code>X-Copilot-Host-Headers</code> 的編碼、長度、名稱或值不符合限制，詳見「帶入自訂的值給 MCP 工具」</td></tr><tr><td>400</td><td><code>content_filter</code></td><td><code>guardrails_blocked</code></td><td>內容被 Agent 的護欄擋下，請調整輸入內容</td></tr><tr><td>401</td><td><code>invalid_request_error</code></td><td><code>invalid_header</code></td><td>檢查是否有 <code>Authorization</code> Header，以及格式是否為 <code>Bearer &#x3C;API Key></code></td></tr><tr><td>401</td><td><code>invalid_request_error</code></td><td><code>invalid_api_key</code></td><td>確認 API Key 是否正確</td></tr><tr><td>401</td><td><code>invalid_request_error</code></td><td><code>api_key_expired</code></td><td>API Key 已過期，請聯絡管理員延長或重新建立</td></tr><tr><td>403</td><td><code>invalid_request_error</code></td><td><code>api_key_disabled</code></td><td>聯絡管理員確認 API Key 狀態</td></tr><tr><td>403</td><td><code>invalid_request_error</code></td><td><code>assistant_disabled</code></td><td>Agent 已停用，請聯絡 Agent 管理員</td></tr><tr><td>403</td><td><code>invalid_request_error</code></td><td><code>assistant_permission_denied</code></td><td><code>permission_user_id</code> 沒有這個 Agent 的使用權限</td></tr><tr><td>403</td><td><code>invalid_request_error</code></td><td><code>usage_user_not_allowed</code></td><td><code>usage_user_id</code> 不是 <code>permission_user_id</code>、API Key 建立者，也沒有這個 Agent 的使用權限</td></tr><tr><td>403</td><td><code>invalid_request_error</code></td><td><code>model_permission_denied</code></td><td>執行的使用者沒有 Agent 所用模型的使用權限</td></tr><tr><td>403</td><td><code>insufficient_quota</code></td><td><code>budget_exceeded</code></td><td>已超過配額或預算，請聯絡管理員</td></tr><tr><td>404</td><td><code>invalid_request_error</code></td><td><code>not_found</code></td><td>確認 thread 或 file 是否存在，並確認是否屬於目前 API Key</td></tr><tr><td>404</td><td><code>invalid_request_error</code></td><td><code>thread_not_found</code></td><td><code>thread_id</code> 不存在，或不屬於目前 API Key</td></tr><tr><td>409</td><td><code>invalid_request_error</code></td><td><code>human_action_unsupported</code></td><td>這一輪停在需要有人作答的互動卡片（例如工作流程的「人工輸入」節點），Agent API 無法作答，請求已取消。請改在 AI Studio 對話中使用，或從工作流程移除這個節點</td></tr><tr><td>4xx</td><td><code>invalid_request_error</code></td><td><code>invalid_file</code></td><td>檔案被拒絕（例如格式或大小不符），請依訊息內容調整</td></tr><tr><td>422</td><td><code>invalid_request_error</code></td><td><code>invalid_request</code></td><td>檢查 <code>model</code> 等必填欄位與資料格式</td></tr><tr><td>429</td><td><code>rate_limit_error</code></td><td><code>rate_limit_exceeded</code></td><td>依 <code>Retry-After</code> 等待後重試</td></tr><tr><td>429</td><td><code>rate_limit_error</code></td><td><code>too_many_auth_failures</code></td><td>同一來源驗證失敗次數過多，依 <code>Retry-After</code> 等待後重試</td></tr><tr><td>429</td><td><code>rate_limit_error</code></td><td><code>controller_throttle</code></td><td>服務忙碌，稍後重試</td></tr><tr><td>429</td><td><code>rate_limit_error</code></td><td><code>chat_throttle_timeout</code></td><td>等待可用處理槽逾時，稍後重試</td></tr><tr><td>500</td><td><code>server_error</code></td><td><code>workflow_failed</code></td><td>Agent workflow 執行失敗，依 <code>reason</code> 與 <code>retryable</code> 處理，詳見「判斷執行失敗的原因」</td></tr><tr><td>500</td><td><code>server_error</code></td><td><code>cancelled</code></td><td>工作已取消</td></tr><tr><td>500</td><td><code>server_error</code></td><td><code>chat_failed</code></td><td>Chat 執行失敗</td></tr><tr><td>503</td><td><code>server_error</code></td><td><code>streaming_unavailable</code></td><td>串流暫時無法使用，可改用 <code>stream=false</code></td></tr><tr><td>503</td><td><code>server_error</code></td><td><code>user_lookup_failed</code></td><td>暫時無法查詢使用者資料，稍後重試</td></tr><tr><td>503</td><td><code>server_error</code></td><td><code>database_busy</code></td><td>資料庫連線使用量過高或已飽和</td></tr><tr><td>503</td><td><code>server_error</code></td><td><code>database_unavailable</code></td><td>資料庫暫時無法連線</td></tr><tr><td>503</td><td><code>server_error</code></td><td><code>chat_interrupted</code></td><td>等待可用處理槽時被中斷</td></tr><tr><td>504</td><td><code>server_error</code></td><td><code>database_timeout</code></td><td>資料庫查詢逾時</td></tr><tr><td>504</td><td><code>server_error</code></td><td><code>timeout</code></td><td>Request 執行逾時，詳見「串流回應 - 等待上限」</td></tr></tbody></table>

## Request 與 Response 欄位參考

### Chat Completions Request Body

| 欄位                             | 型別      | 必填  | 說明                                              |
| ------------------------------ | ------- | --- | ----------------------------------------------- |
| `model`                        | string  | 是   | Agent ID，支援 `assistant:` 前綴                     |
| `messages`                     | array   | 是   | 本次傳送的訊息                                         |
| `thread_id`                    | string  | 否   | 對話或 session ID，支援 `thread-` 前綴                  |
| `stream`                       | boolean | 否   | 是否以 SSE 串流回傳，預設 `false`                         |
| `stream_options.include_usage` | boolean | 否   | 串流時是否在最後多送一筆 Token 用量，預設不送                      |
| `tools`                        | array   | 否   | 目前僅保留相容，不建議作為正式能力依賴                             |
| `metadata.permission_user_id`  | string  | 視設定 | 以指定使用者的權限執行；API Key 的「權限歸屬」為「依使用者」時必填           |
| `metadata.usage_user_id`       | string  | 視設定 | Token 用量算在指定使用者；API Key 的「Token 用量歸屬」為「依使用者」時必填 |
| `metadata.user_id`             | string  | 否   | 舊欄位，只有升級前建立的 API Key 可使用                        |

### Chat Completions Response

<table data-search="false"><thead><tr><th>欄位</th><th>型別</th><th>說明</th></tr></thead><tbody><tr><td><code>id</code></td><td>string</td><td>回應 ID，格式為 <code>chatcmpl-...</code></td></tr><tr><td><code>object</code></td><td>string</td><td>固定為 <code>chat.completion</code></td></tr><tr><td><code>created</code></td><td>number</td><td>建立時間，格式為 epoch seconds</td></tr><tr><td><code>model</code></td><td>string</td><td>原樣回傳 Request 中的 <code>model</code></td></tr><tr><td><code>thread_id</code></td><td>string</td><td>本次對話 ID，格式為 <code>thread-...</code></td></tr><tr><td><code>choices</code></td><td>array</td><td>回應結果，目前固定為 1 筆 choice</td></tr><tr><td><code>usage</code></td><td>object</td><td>Token 統計；系統可取得時回傳。內含結算狀態 settle_state，不是 FINAL 時數字還可能改變</td></tr></tbody></table>

`choices[0]` 欄位：

| 欄位                | 說明                              |
| ----------------- | ------------------------------- |
| `message.role`    | 固定為 `assistant`                 |
| `message.content` | Agent 回應文字                      |
| `text`            | 與 `message.content` 相同，用於相容舊客戶端 |
| `finish_reason`   | 固定為 `stop`                      |

## 已知限制

串接前請留意以下限制：

* `tools` 欄位目前僅保留介面相容，不建議作為正式能力依賴
* 較早的 messages 不會完整映射成 Agent 內部的 workflow 歷史
* 延續對話時應使用同一個 `thread_id`
* `GET /v1/threads` 的 `order` 目前尚未實際改變排序結果
* `GET /v1/threads/{thread_id}/messages` 的 `after` 與 `before` 目前保留相容，但尚未實際生效
* 檔案送入 workflow 前會先進行 API Key 綁定檢查
* 共用檔案在刪除前，需由外部系統自行評估影響範圍
* `stream=false` 逾時後 Agent 仍會在背景執行，重試會讓同一件事再執行一次

## 串接驗收檢查表

正式上線前，建議依序確認：

* 已取得正確的主機位址、API Key 與 Agent ID
* 已確認 API Key 可正常通過 Bearer Token 認證
* 若代指定使用者執行，已確認 API Key 的「權限歸屬」與「Token 用量歸屬」設定，並完成 Agent 權限檢查
* 已用 Agent 健康檢查確認 Agent 的設定沒有問題
* 已成功完成一筆 `stream=false` 的最小 Chat 請求
* 已正確讀取 `choices[0].message.content`
* 已保存 API 回傳的 `thread_id`
* 已使用相同 `thread_id` 驗證續聊
* 如需附件，已驗證檔案上傳、`file_id` 引用與 API Key 綁定
* 如需帶入自訂的值給 MCP 工具，已驗證工具收到的值正確
* 已針對 429、503、504 設計有限次數的 retry 與 backoff
* 已針對 `workflow_failed` 依 `retryable` 決定是否重試
* 已保留必要的錯誤紀錄與追蹤資訊
* 如需逐字顯示，已驗證 `stream=true` 的 SSE 回應與 `data: [DONE]` 結尾
* 已確認刪除 thread 或 file 不會影響其他使用中的流程

## 常見問題

<details>

<summary>為什麼 API 回傳 401？</summary>

請確認 Request Header 是否包含：

```http
Authorization: Bearer <api_key_plain>
```

若格式正確，請再確認 API Key 是否有效、是否已過期。

</details>

<details>

<summary>為什麼權限檢查回傳 HTTP 200，卻仍無法使用 Agent？</summary>

權限檢查 API 在缺少參數或沒有權限時，仍可能回傳 HTTP 200。請以 `resultSet.hasPermission` 的值作為判斷依據。

</details>

<details>

<summary>為什麼傳入完整 messages，Agent 仍沒有延續前文？</summary>

目前系統會以最後一則 user message 作為主要輸入，較早的訊息不會完整重建成 workflow 歷史。請保存並傳入同一個 `thread_id` 來延續對話。

</details>

<details>

<summary>為什麼 Agent 沒有讀到附件？</summary>

請確認：

1. `file_id` 是否正確
2. 檔案是否由目前使用的 API Key 上傳
3. `content` 中的檔案項目是否使用 `type: "file"`
4. `file_data` 是否為可正確解碼的 Base64 或 data URI

</details>

<details>

<summary>遇到 429 時應該多久後重試？</summary>

請讀取 Response Header 中的 `Retry-After`，等待指定時間後再重試。

</details>

<details>

<summary>可以直接開啟 stream=true 嗎？</summary>

可以。`stream=true` 會以 SSE 逐段回傳，格式與 OpenAI 的串流回應相同，最後以 `data: [DONE]` 結尾，詳見「串流回應」。如果收到 503 `streaming_unavailable`，代表串流暫時無法使用，可改用 `stream=false`。

</details>

<details>

<summary>舊的 metadata.user_id 還能用嗎？</summary>

只有升級前建立的 API Key 還能使用。新建立的 API Key 請依「權限歸屬」與「Token 用量歸屬」的設定，改帶 `metadata.permission_user_id` 與 `metadata.usage_user_id`，詳見「代指定使用者執行」。

</details>

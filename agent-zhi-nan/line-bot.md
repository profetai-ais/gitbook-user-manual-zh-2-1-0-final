---
description: >-
  把 Agent 接到 LINE 官方帳號：啟用 Messaging API、貼上憑證、設定 Webhook、關閉自動訊息，並邀請 Bot 進群組。
---

# 接到 LINE

完成這一頁後，現場人員可以在 LINE 直接問官方帳號，或在群組 @Bot 提問。完整案例請看[通訊平台 Bot：設備維修助手](tong-xun-bot.md)。

> 注意：**任何加好友的人都能問這個 Bot**，而且以你的權限取得回答，用量也算在你身上。LINE 沒有公司或組織的限制，請只接可以公開的資料，**不要接內部資料**。

## 事前準備

| 需要什麼 | 找誰 |
| --- | --- |
| 這個 Agent 的編輯權限 | Agent 管理員 |
| LINE 官方帳號與它的管理權限。還沒有時先建立一個 | 官方帳號的擁有者，通常是行銷或 IT |
| 決定要用哪個服務提供者（Provider），選定後不能改 | 官方帳號的擁有者 |
| AI Studio 能從網際網路以 HTTPS 連到，且不能用自簽憑證 | AI Studio 系統管理員 |

第一次使用官方帳號後台時，會出現兩頁同意畫面：「同意我們使用您的資訊」與「LINE官方帳號使用條款更新啟事」。請由帳號擁有者自己閱讀並確認。

## 步驟 1：在 AI Studio 建立 Bot

1. 開啟 Agent，在功能選單點擊「整合」，選擇「Bot」分頁。
2. 點擊「建立」。你會看到「建立 Bot」視窗。
3. 輸入名稱，例如 `Equipment Assistant (LINE)`。
4. 「平台」選擇 LINE，點擊「建立」。你會看到「連線設定」視窗，分成四步：「啟用 Messaging API」、「填入憑證」、「設定 Webhook」、「關閉自動訊息」。

在這裡填的 Bot 名稱只在 AI Studio 裡辨識用。同事在 LINE 上看到的是官方帳號的名稱，要到 LINE 官方帳號後台設定。

## 步驟 2：啟用 Messaging API

1. 在「連線設定」點擊「開啟 LINE 官方帳號後台」，選擇要使用的官方帳號。
2. 點擊右上角的「設定」，在左側選單點擊「Messaging API」，再點擊啟用 Messaging API 的按鈕。
3. 選擇服務提供者，或建立新的。閱讀「LINE官方帳號API服務條款」後點擊「同意」。
4. 你會看到「請注意，一旦與提供者連動即無法變更或解除。」確認服務提供者正確，再點擊「確定」，Messaging API 就會啟用。

## 步驟 3：貼上憑證

<figure><img src="../.gitbook/assets/bot-credentials-line.png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>Channel secret</td><td>用來確認訊息真的來自 LINE</td></tr><tr><td>2</td><td>Channel access token</td><td>Bot 送出訊息用的權杖</td></tr><tr><td>3</td><td>儲存</td><td>驗證並儲存憑證，成功後 Bot 就會啟用</td></tr></tbody></table>

1. 在 AI Studio 的「連線設定」點擊「下一步」，前往「填入憑證」。
2. 取得兩個值，貼到對應欄位：

   | 欄位 | 位置 |
   | --- | --- |
   | Channel secret | 官方帳號後台 → 設定 → Messaging API → Channel secret |
   | Channel access token | LINE Developers → Messaging API → Channel access token (long-lived) → Issue |

3. 點擊「儲存」。你會看到憑證驗證成功，Bot 變成啟用。

> 注意：Channel secret 只檢查格式。貼成別的 32 碼值也存得進去，但會收不到訊息，所以一定要做下一步的 Verify。

## 步驟 4：設定 Webhook <a href="#she-ding-webhook" id="she-ding-webhook"></a>

<figure><img src="../.gitbook/assets/bot-line-verify-success.png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>Webhook URL</td><td>貼上 AI Studio 的「訊息端點」</td></tr><tr><td>2</td><td>Verify</td><td>測試 LINE 能不能連到 AI Studio</td></tr><tr><td>3</td><td>Use webhook</td><td>要開啟，Bot 才收得到訊息</td></tr><tr><td>4</td><td>Success</td><td>出現這個訊息代表連線成功</td></tr></tbody></table>

1. 在「連線設定」的「設定 Webhook」複製「訊息端點」，再點擊「開啟 LINE Developers」。
2. 開啟這個官方帳號的 Messaging API 頁面，找到 Webhook settings。
3. 在 Webhook URL 貼上訊息端點，點擊 Update。
4. 開啟 Use webhook。
5. 點擊 Verify。你會看到 Success。

Verify 要在憑證儲存後才會成功。沒有出現 Success 時，請先確認 Channel secret 與網址。

## 步驟 5：關閉自動訊息

沒有關閉時，使用者會同時收到 LINE 的罐頭回覆。

<figure><img src="../.gitbook/assets/bot-line-response-settings.png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>回應設定</td><td>在左側選單開啟這一頁</td></tr><tr><td>2</td><td>加入好友的歡迎訊息</td><td>關閉</td></tr><tr><td>3</td><td>自動回應訊息</td><td>關閉</td></tr></tbody></table>

1. 在官方帳號後台點擊「設定」，選擇「回應設定」。
2. 關閉「自動回應訊息」。
3. 關閉「加入好友的歡迎訊息」。
4. 回到 AI Studio 的「連線設定」，點擊「完成」。

## 步驟 6：傳第一則訊息

1. 用 LINE 掃描 LINE Developers 的 Messaging API 頁面上的 QR code，把官方帳號加為好友。
2. 在 1 對 1 聊天輸入問題，不用 @：

   ```text
   PK-300 出現 E-204，要怎麼處理？
   ```

   你會看到三個彩色圓點的載入動畫，表示 Bot 正在處理，接著收到純文字的回答。載入動畫只有在手機上看得到。

## 步驟 7：邀請 Bot 進群組 <a href="#yao-qing-jin-qun-zu" id="yao-qing-jin-qun-zu"></a>

官方帳號預設不能加入群組，要先開啟。

<figure><img src="../.gitbook/assets/bot-line-account-settings.png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>帳號設定</td><td>在左側「設定」選單</td></tr><tr><td>2</td><td>接受邀請加入群組或多人聊天室</td><td>在「加入群組或多人聊天室」選擇這一項。LINE Developers 上對應的項目是 Allow bot to join group chats</td></tr></tbody></table>

1. 在官方帳號後台點擊「設定」，選擇「帳號設定」。
2. 在「加入群組或多人聊天室」選擇「接受邀請加入群組或多人聊天室」。
3. 在 LINE 群組邀請這個官方帳號加入。
4. 在群組輸入 `@`，選擇 Bot，再輸入問題。你會看到 Bot 回在群組裡。

連線完成了。回到案例頁繼續[步驟 4：技術員提問](tong-xun-bot.md#ti-wen)。

## LINE 的使用方式

* **1 對 1 直接回，群組要 @Bot。** @All 不會觸發 Bot。
* **群組成員共用一段對話。** 別人剛問過的內容，Bot 也會當成前文。換題目前，請先在群組 @Bot 並輸入「重新開始」。
* **群組沒有載入動畫。** 送出後請稍等，不用重複發問。
* **回答是純文字**，不會有粗體等格式。
* **群組改名最多 7 天才會反映**在 AI Studio 的通知目的地，不影響通知送達。

## 每月訊息額度 <a href="#mei-yue-e-du" id="mei-yue-e-du"></a>

LINE 官方帳號每月可主動送出的訊息數量，依帳號的方案而定。下列訊息會扣額度：

| 訊息 | 是否扣額度 |
| --- | --- |
| 50 秒內送出的回答 | 不扣。回答太長而分成多則時，第二則起會扣 |
| 超過 50 秒才送出的回答 | 扣 |
| 排程結果、依條件通知、對話中要求的通知、測試訊息 | 扣 |

節省額度的方法：

* 良率這類通知，寫明條件成立才送，不要每次都送。
* 在 Agent 的指令要求簡短回答，並移除用不到的工具，讓回答快一點。

額度用完時，主動通知與較慢的回答會送不出去。請等下個月恢復，或到 LINE 官方帳號升級方案。

## 問題排除

### 儲存憑證時欄位標紅

* **Channel secret：** 顯示「格式不正確，應為 32 個字元（0–9、a–f），請重新複製後再貼上。」時，請重新複製，注意不要多出空白。
* **Channel access token：** 顯示「LINE 不接受這個 Token，請重新複製後再貼上。」時，請到 LINE Developers 重新複製。

標紅時這次輸入的內容不會存進去，原本可用的憑證不受影響。

### Bot 沒有回覆 <a href="#mei-you-hui-fu" id="mei-you-hui-fu"></a>

* 在 LINE Developers 點擊 Verify。沒有出現 Success 時，多半是 Channel secret 貼成別的值，或 Webhook URL 不正確。
* 確認 Use webhook 已開啟。
* 在群組中要 @Bot 本身，@All 不算，而且 @ 後面要有問題。
* 其他原因請看[案例頁的問題排除](tong-xun-bot.md#wen-ti-pai-chu)。

### 官方帳號無法加入群組

回到[步驟 7](line-bot.md#yao-qing-jin-qun-zu)，確認已選擇「接受邀請加入群組或多人聊天室」。

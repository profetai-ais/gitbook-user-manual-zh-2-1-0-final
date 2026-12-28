---
description: >-
  把 Agent 接到 Slack、Microsoft Teams 或 LINE，讓同事在平常用的通訊軟體裡直接向 Agent
  發問，也能把排程結果或通知推送到指定的頻道或私訊。
---

# Bot

## Bot 是什麼

Bot 讓 Agent 出現在你們平常使用的通訊軟體裡。例如把「設備維修查詢」Agent 接到工廠的 Slack 頻道，同事在頻道輸入「@維修小幫手 3 號機台的異常代碼 E07 是什麼意思」，Agent 就會在同一個討論串回覆，不需要另外開啟 AI Studio。

目前支援以下平台：

* **Slack**
* **Microsoft Teams**
* **LINE**

使用時的運作方式如下：

* 私訊 Bot，或在頻道、群組裡 @Bot，Agent 才會回覆。頻道裡沒有 @Bot 的訊息不會處理。
* Agent 處理期間，平台上會顯示思考中的提示。
* Agent 會回在原本的私訊或原本的討論串。
* 透過 Bot 的對話，都以**建立這個 Bot 的人**的身分執行，Token 用量也計入建立者。

{% hint style="info" %}
使用 Bot 前，請先確認：

* AI Studio 有外部連得到的 HTTPS 網址，Slack、Teams、LINE 才能把訊息送進來。不確定時請洽系統管理員。
* 你有這個 Agent 的編輯權限。
* 你可以在對應的平台建立 App 或官方帳號；沒有權限時，請洽公司的平台管理員協助。
{% endhint %}

## 開啟 Bot 分頁

{% hint style="warning" %}
**待補圖**（重拍下圖）：Agent 設定頁 → 整合 → Bot，標註 1「建立」、2「啟用」、3「名稱」、4 列操作（呼叫紀錄、連線設定、編輯、刪除）、5 右上角「⋮」選單
{% endhint %}

<figure><img src="../.gitbook/assets/bot-list-v2.jpg" alt=""><figcaption></figcaption></figure>

在 Agent 設定頁點擊左側的「整合」，再選擇「Bot」分頁。

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>建立</td><td>替這個 Agent 建立一個 Bot</td></tr><tr><td>2</td><td>啟用</td><td>滑鼠移到圖示上，可查看啟用或停用。還沒完成連線設定的 Bot 會顯示「停用：尚未完成連線設定」</td></tr><tr><td>3</td><td>名稱</td><td>點擊名稱可開啟「連線設定」</td></tr><tr><td>4</td><td>列操作</td><td>將滑鼠移到該列上，可使用呼叫紀錄、連線設定、編輯與刪除</td></tr><tr><td>5</td><td>「⋮」</td><td>選擇「呼叫紀錄」，可查看這個 Agent 所有 Bot 的紀錄，詳見下方「查看呼叫紀錄」</td></tr></tbody></table>

清單也會顯示平台、建立者、最後活動與修改日期。「最後活動」是 Bot 最後一次收到平台訊息的時間，可以用來確認 Bot 有沒有收到訊息。

## 建立 Bot

建立 Bot 分成兩個階段：先在 AI Studio 建立 Bot，再依「連線設定」視窗的步驟到平台完成設定，並把平台提供的憑證填回 AI Studio。

<figure><img src="../.gitbook/assets/bot-create-v3.jpg" alt=""><figcaption></figcaption></figure>

1. 在「Bot」分頁點擊右上角的「建立」。
2. 輸入名稱。這個名稱也會當成平台上 App 的預設名稱，太長時可能會被截短。
3. 選擇平台。
4. 點擊「建立」，系統會接著開啟「連線設定」視窗。請依選擇的平台，參照下方的說明完成設定。

> 注意：平台建立後無法修改。選錯平台時，請刪除後重新建立。

### 使用連線設定視窗

<figure><img src="../.gitbook/assets/bot-setup-wizard-v2.jpg" alt=""><figcaption></figcaption></figure>

「連線設定」視窗一次顯示一個步驟，各平台的步驟不同，操作方式相同。上圖以 Slack 為例。

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>步驟</td><td>顯示目前在哪一步，點擊步驟名稱可以直接切換</td></tr><tr><td>2</td><td>操作說明</td><td>這一步要在平台上做的事，以及開啟平台或複製設定的按鈕</td></tr><tr><td>3</td><td>平台截圖</td><td>平台畫面的參考圖</td></tr><tr><td>4</td><td>下一步</td><td>前往下一個步驟</td></tr></tbody></table>

中途關閉視窗後，在清單點擊 Bot 名稱即可繼續。

> 注意：
>
> * 輸入憑證後還沒儲存就關閉視窗，剛才輸入的內容不會保留，下次要重新貼上。
> * 憑證貼錯時，視窗會標出需要確認的欄位，請重新複製後再貼上。

### 連接 Slack

<figure><img src="../.gitbook/assets/bot-slack-credentials-v2.jpg" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>憑證</td><td>填入 Bot User OAuth Token 與 Signing Secret</td></tr><tr><td>2</td><td>儲存</td><td>儲存時會向 Slack 驗證憑證，成功後 Bot 就會啟用</td></tr></tbody></table>

1. 在「選擇 Workspace」步驟點擊「在 Slack 建立 App」。Bot 需要的權限與事件都已經自動填好，不需要逐項設定。
2. 在 Slack 的頁面選擇要安裝的 Workspace，點擊 **Next**。
3. 確認摘要，點擊 **Create and Install**，再於授權頁點擊「允許」。
4. 在 Slack App 的 **OAuth & Permissions** 複製 Bot User OAuth Token（以 `xoxb-` 開頭），在 **Basic Information** 的 **App Credentials** 複製 Signing Secret。
5. 回到 AI Studio 的「填入憑證」步驟，填入兩個憑證，點擊「儲存」。
6. 在 Slack 私訊 Bot，或在頻道輸入 `/invite @Bot 名稱` 把 Bot 加進頻道，再 @Bot 發問，確認會收到回覆。沒有回覆時，請檢查 Signing Secret 是否貼錯。

「在 Slack 建立 App」無法自動帶入設定時，可以點擊「複製 Manifest」，到 Slack API 網站選擇 **Create New App → From a manifest**，貼上後建立 App。

### 連接 Microsoft Teams

<figure><img src="../.gitbook/assets/bot-teams-credentials-v2.jpg" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>憑證</td><td>填入應用程式（用戶端）ID、用戶端密碼與目錄（租用戶）ID</td></tr><tr><td>2</td><td>儲存</td><td>儲存時會驗證憑證，成功後 Bot 就會啟用</td></tr></tbody></table>

1. 在「建立 Azure Bot」步驟點擊「開啟 Azure Portal」，建立一個 Azure Bot。**Type of App** 選擇 Single Tenant，**Creation type** 選擇 Create new Microsoft App ID。
2. 切換到「設定端點與頻道」步驟，複製訊息端點。在 Azure Bot 的「組態」貼到「訊息端點」，點擊「套用」。
3. 在 Azure Bot 的「頻道」加入 Microsoft Teams。
4. 切換到「填入憑證」步驟，依下表填入三個憑證，點擊「儲存」。
5. 切換到「安裝 App」步驟，點擊「下載 App 套件」。憑證儲存後才能下載。
6. 點擊「開啟 Teams Developer Portal」，在 **Apps → Import app** 上傳剛才下載的套件。
7. 在 Teams 開啟 App，傳一則訊息給 Bot，確認會收到回覆。

| 憑證          | 到哪裡複製                                             |
| ----------- | ------------------------------------------------- |
| 應用程式（用戶端）ID | Azure Bot 的「組態」，Microsoft App ID                  |
| 用戶端密碼       | Microsoft App ID 旁的「管理密碼」，新增用戶端密碼後複製「值」，不是「祕密識別碼」 |
| 目錄（租用戶）ID   | Azure Bot 的「組態」，應用程式租用戶識別碼                        |

> 注意：用戶端密碼的「值」只會出現一次，離開 Azure 頁面前，請先貼到 AI Studio。

### 連接 LINE

<figure><img src="../.gitbook/assets/bot-line-credentials-v2.jpg" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>憑證</td><td>填入 Channel secret 與 Channel access token</td></tr><tr><td>2</td><td>儲存</td><td>儲存時會驗證憑證，成功後 Bot 就會啟用</td></tr></tbody></table>

1. 在「啟用 Messaging API」步驟點擊「開啟 LINE 官方帳號後台」。還沒有 LINE 官方帳號時，請先建立一個。
2. 在官方帳號後台的 **設定 → Messaging API** 啟用 Messaging API，選擇服務提供者，點擊「同意」。
3. 切換到「填入憑證」步驟，填入 Channel secret 與 Channel access token，點擊「儲存」。
   * Channel secret：在官方帳號後台的 **設定 → Messaging API** 複製。
   * Channel access token：在 LINE Developers 的 **Messaging API** 頁籤，於 Channel access token (long-lived) 點擊 **Issue** 後複製。
4. 切換到「設定 Webhook」步驟，複製訊息端點，再點擊「開啟 LINE Developers」，貼到 **Webhook URL**，點擊 **Update**。
5. 開啟 **Use webhook**，再點擊 **Verify**。憑證儲存後，Verify 才會成功。
6. 要在群組使用時，開啟 **Allow bot to join group chats**。
7. 切換到「關閉自動訊息」步驟，在官方帳號後台的「回應設定」關閉「自動回應訊息」與「加入好友的歡迎訊息」。沒有關閉時，使用者會同時收到 LINE 的罐頭回覆。
8. 在 LINE 傳一則訊息給 Bot，確認會收到回覆。

> 注意：Agent 超過約一分鐘才回覆時，LINE 會改用推播傳送，並消耗官方帳號每月的訊息額度。

## 管理 Bot

### 更換憑證

點擊 Bot 名稱或該列的「連線設定」，在「填入憑證」步驟填入新的憑證後儲存。沒有要更換的欄位留空，會沿用原本的憑證。已停用的 Bot 更換憑證後，仍然維持停用。

> 注意：只有 Bot 的建立者或 Agent 管理員，可以更換憑證與修改通知目的地。

### 設定通知目的地 <a href="#she-ding-tong-zhi-mu-di-di" id="she-ding-tong-zhi-mu-di-di"></a>

通知目的地是 Bot 可以主動推送訊息的頻道或私訊。設定好之後，排程就能把執行結果傳到這些地方，例如每天早上把良率摘要傳到「生產會報」頻道；也可以在對話中請 Agent 傳送，詳見下方「請 Agent 通知頻道」。每個 Bot 最多可以設定 20 個。

{% hint style="warning" %}
**待補圖**：Agent 設定頁 → 整合 → Bot，在已連線並啟用的 Slack Bot 點擊「編輯」，捲到通知目的地，標註 1「選擇頻道或對話」、2「加入所選頻道」、3「目的地名稱」、4「傳送測試訊息」
{% endhint %}

1. 先讓對話出現在清單中：
   * **Slack**：在頻道輸入 `/invite @Bot 名稱`，或私訊 Bot 一次。
   * **Teams、LINE**：在頻道或群組 @Bot 一次，或私訊 Bot 一次。
2. 點擊該列的「編輯」。Bot 要先完成連線設定並啟用，才能挑選對話；還沒連線時，可以點擊「前往連線設定」。
3. 選擇頻道或私訊，可以一次選多個，再點擊「加入所選頻道」。
4. 視需要修改目的地的名稱，名稱不可重複。建立排程的人會看到這個名稱。
5. 點擊「傳送測試訊息」，確認訊息送得到。
6. 點擊「儲存」。

頻道在平台上改名後，會顯示「平台上的名稱已變更」，可以選擇「改用新名稱」或「保留原名」。

設定完成後，到排程的通知設定選擇目的地，詳見[排程](../gong-zuo-zhi-nan/pai-cheng.md#cong-pai-cheng-guan-li-ye-mian-jian-li)。

### 請 Agent 通知頻道 <a href="#qing-agent-tong-zhi-pin-dao" id="qing-agent-tong-zhi-pin-dao"></a>

設定好通知目的地後，可以在對話中請 Agent 把內容傳到頻道，也可以在排程指令中寫明條件，條件成立時才通知。例如在對話中輸入「把這份異常摘要傳到 @生產會報」，或在排程指令寫「良率低於 95% 時通知 @生產會報」。

1. 在對話或排程指令的輸入框輸入「@」。
2. 在選單中找到「Bot · Bot 名稱」，選擇一個頻道、群組或私訊；要通知這個 Bot 的所有頻道與群組時，選擇「所有頻道」。
3. 寫明要傳送的內容或條件後送出。

> 注意：
>
> * 「所有頻道」不包含私訊。
> * 一次傳送的內容最多 3,000 字。
> * 在 Slack、Teams 與 Bot 對話時，也可以請 Agent 通知，但只能傳到同一個 Bot 的通知目的地。LINE、Web App、Agent API 與 Webhook 不支援。
> * 只有聊天 Agent 可以使用，工作流程 Agent 與 Claw Agent 不支援。

排程指令的用法詳見[排程 - 條件式通知](../gong-zuo-zhi-nan/pai-cheng.md#tiao-jian-shi-tong-zhi)。

### 查看呼叫紀錄 <a href="#cha-kan-hu-jiao-ji-lu" id="cha-kan-hu-jiao-ji-lu"></a>

Bot 每收到一則訊息、每推送一次通知，都會留下一筆紀錄。Bot 沒有回覆，或排程結果沒有送到時，可以在這裡查出是哪一次、什麼原因。

{% hint style="warning" %}
**待補圖**：Agent 設定頁 → 整合 → Bot → 呼叫紀錄，標註 1「狀態」、2「類型」、3「對象」、4「原因」、5「查看詳情」與「檢視對話」
{% endhint %}

呼叫紀錄有兩個入口：

* **只看一個 Bot**：將滑鼠移到該列上，點擊「呼叫紀錄」。
* **看這個 Agent 的所有 Bot**：點擊清單右上角的「⋮」，選擇「呼叫紀錄」。已刪除的 Bot 只能從這裡查。

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>狀態</td><td>處理中、已完成、失敗或未送出</td></tr><tr><td>2</td><td>類型</td><td>收到訊息、排程推送、依條件通知、測試訊息或連線檢查</td></tr><tr><td>3</td><td>對象</td><td>訊息所在的頻道或私訊</td></tr><tr><td>4</td><td>原因</td><td>失敗或未送出的原因與處理方式</td></tr><tr><td>5</td><td>查看詳情、檢視對話</td><td>「查看詳情」會列出 AI Studio 與平台之間的每次往來；「檢視對話」可查看 Agent 當時的回覆</td></tr></tbody></table>

> 注意：
>
> * 紀錄不保存訊息文字，只顯示字數。
> * Signing Secret 或 Channel secret 填錯時，平台送來的訊息會直接被拒絕，不會留下紀錄。
> * 紀錄會依[配置 - 稽核日誌保留期](../xi-tong-she-ding-zhi-nan/pei-zhi.md)設定的天數清除。

### 補上 Slack 權限

Slack App 缺少權限時，「編輯」視窗的通知目的地上方會列出缺少的權限與處理步驟。各權限的用途如下：

| 權限                  | 用途                        |
| ------------------- | ------------------------- |
| `app_mentions:read` | 收到頻道裡 @Bot 的訊息            |
| `im:history`        | 讀取私訊內容，缺少時私訊 Bot 不會有反應    |
| `chat:write`        | 發送回覆與排程結果，缺少時 Bot 什麼都送不出去 |
| `channels:read`     | 列出已加入的公開頻道                |
| `groups:read`       | 列出已加入的私人頻道                |
| `users:read`        | 顯示私訊對象的名字，缺少時只顯示使用者 ID    |

1. 開啟 Slack API，選擇這個 App。
2. 到 **OAuth & Permissions → Bot Token Scopes**，加入缺少的權限。
3. 到 **Install App**，重新安裝到 Workspace。
4. 回到 AI Studio，重新開啟「編輯」視窗。

### 停用或刪除 Bot

* **停用**：在「編輯」視窗關閉「啟用」，或在清單勾選多個 Bot 後批次停用。停用後 Bot 不會回覆，設定會保留。
* **重新啟用**：在「編輯」視窗開啟「啟用」，或在清單勾選後批次啟用。還沒完成連線設定的 Bot 不能啟用。
* **刪除**：點擊該列的「刪除」，或在清單勾選多個 Bot 後批次刪除。刪除後 Bot 不再回覆，用到它的排程推送也會停止，而且無法復原。Slack、Teams 或 LINE 上的 App 不會一起刪除，不再使用時請到平台另外處理。

> 注意：同一個平台 App 同時只能有一個啟用中的 Bot。

## Bot 發生錯誤時

Bot 發生錯誤時，請到「呼叫紀錄」查看原因與處理方式，清單的「啟用」圖示不會改變。建立者也會收到標題為「Bot 串接發生錯誤：名稱」的系統通知。同一個 Bot 的同一種錯誤，24 小時內只通知一次。只影響單一頻道的錯誤不會通知，請查看呼叫紀錄。

| 常見的原因                     | 處理方式                                                   |
| ------------------------- | ------------------------------------------------------ |
| 憑證已失效                     | 到「連線設定」重新輸入憑證                                          |
| Slack App 缺少必要權限          | 依上方「補上 Slack 權限」處理                                     |
| LINE 本月推播額度已用完            | 等下個月額度恢復，或升級 LINE 官方帳號的方案                              |
| Bot 不在這個頻道或對話中            | 先把 Bot 加入該頻道或對話                                        |
| 找不到頻道或對話                  | 確認頻道是否已刪除，再重新選擇通知目的地                                   |
| 頻道已封存                     | 改用其他頻道，或在平台解除封存                                        |
| Bot 建立者的用量已達上限或沒有方案       | 請系統管理員調整建立者的[配額](../xi-tong-she-ding-zhi-nan/pei-e.md) |
| Bot 建立者已沒有這個 Agent 的使用權   | 請 Agent 管理者恢復建立者的權限                                    |
| Agent 處理時間過長，或 Agent 執行失敗 | 點擊「檢視對話」，查看 Agent 的執行過程                                |
| 可能已送出，請到頻道確認              | 平台沒有回應，無法確定有沒有送到。請先到頻道查看，再決定要不要重送                      |

在平台上發問的人，遇到問題時會收到以下訊息：

| 使用者收到的訊息                     | 原因與處理                         |
| ---------------------------- | ----------------------------- |
| 目前使用量已達上限，請聯絡此服務的管理者         | Bot 建立者的配額已用完，請洽系統管理員         |
| 此服務目前無法使用這個 Agent，請聯絡此服務的管理者 | Bot 建立者沒有這個 Agent 的使用權限       |
| 這則訊息處理時間過長，請稍後再試             | Agent 執行太久或排隊太久，請稍後再問一次       |
| 目前無法處理這則訊息，請稍後再試             | 其他錯誤。一直出現時，請 Bot 的管理者查看「呼叫紀錄」 |

## 常見問題

<details>

<summary>在頻道裡發問，Bot 沒有回覆</summary>

請依序確認：訊息有 @Bot、Bot 已加入這個頻道、Bot 已啟用。都沒有問題時，請查看該 Bot 的「呼叫紀錄」。有這則訊息的紀錄時，依「原因」處理；沒有紀錄時，代表 Bot 沒有收到訊息，請依「連線設定」的步驟重新檢查平台設定與憑證。

</details>

<details>

<summary>通知目的地的清單找不到想要的頻道</summary>

Slack 請先在該頻道輸入 `/invite @Bot 名稱`；Teams 與 LINE 請先在該頻道或群組 @Bot 一次，再重新開啟「編輯」視窗。

</details>

<details>

<summary>LINE 使用者同時收到兩則回覆</summary>

LINE 官方帳號的「自動回應訊息」還開著。請到 LINE 官方帳號的設定關閉。

</details>

<details>

<summary>同事沒有 AI Studio 帳號，也可以問 Bot 嗎？</summary>

可以。Bot 以建立者的身分執行，能私訊 Bot 或在頻道 @Bot 的人都可以發問，Token 用量計入建立者。Agent 會用到內部資料時，請先確認 Bot 所在的頻道裡有哪些人。

</details>

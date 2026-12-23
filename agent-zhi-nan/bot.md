---
description: >-
  把 Agent 接到 Slack、Microsoft Teams 或 LINE，讓同事在平常用的通訊軟體裡直接向 Agent
  發問，也能把排程結果推送到指定的頻道或私訊。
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
* Agent 會回在原本的私訊或原本的討論串。
* 透過 Bot 的對話，都以**建立這個 Bot 的人**的身分執行，Token 用量也計入建立者。

{% hint style="info" %}
使用 Bot 前，請先確認：

* AI Studio 有外部連得到的 HTTPS 網址，Slack、Teams、LINE 才能把訊息送進來。不確定時請洽系統管理員。
* 你有這個 Agent 的編輯權限。
* 你可以在對應的平台建立 App 或官方帳號；沒有權限時，請洽公司的平台管理員協助。
{% endhint %}

## 開啟 Bot 分頁

<figure><img src="../.gitbook/assets/bot-list.jpg" alt=""><figcaption></figcaption></figure>

在 Agent 設定頁點擊左側的「整合」，再選擇「Bot」分頁。

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>建立</td><td>替這個 Agent 建立一個 Bot 連線</td></tr><tr><td>2</td><td>狀態</td><td>滑鼠移到圖示上，可查看未連線、啟用、停用或錯誤</td></tr><tr><td>3</td><td>名稱</td><td>點擊名稱可開啟「連線設定」</td></tr><tr><td>4</td><td>最後錯誤</td><td>最近一次出錯的原因與處理方式，滑鼠移上去可查看錯誤碼</td></tr><tr><td>5</td><td>列操作</td><td>將滑鼠移到該列上，可使用連線設定、檢查連線、編輯與刪除。還沒連線的 Bot 沒有「檢查連線」</td></tr></tbody></table>

清單也會顯示平台、接收方式、工作空間／帳號與最後事件的時間。勾選多個 Bot 後，可以一次啟用或停用；還沒填入憑證的 Bot 不能啟用。

## 建立 Bot

建立 Bot 分成兩個階段：先在 AI Studio 建立連線，再到平台完成設定，並把平台提供的憑證填回 AI Studio。

<figure><img src="../.gitbook/assets/bot-create.jpg" alt=""><figcaption></figcaption></figure>

1. 在「Bot」分頁點擊右上角的「建立」。
2. 輸入名稱。這個名稱也會當成平台上 App 的預設名稱，太長時可能會被截短。
3. 選擇平台。選擇 Slack 時，下方會列出 Bot 需要的權限，可展開查看每個權限的用途。
4. 點擊「建立」，系統會接著開啟「連線設定」視窗。請依選擇的平台，參照下方的說明完成設定。

> 注意：平台與接收方式建立後無法修改。選錯平台時，請刪除後重新建立。

### 連接 Slack

<figure><img src="../.gitbook/assets/bot-slack.jpg" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>Manifest 與 Slack API</td><td>複製或下載 Manifest，並開啟 Slack API 網站。Bot 需要的權限與事件都已經寫在 Manifest 裡，不需要逐項設定</td></tr><tr><td>2</td><td>事件網址</td><td>Slack 把訊息送到 AI Studio 的網址，已包含在 Manifest 裡</td></tr><tr><td>3</td><td>憑證</td><td>填入 Bot User OAuth Token 與 Signing Secret</td></tr><tr><td>4</td><td>儲存</td><td>儲存時會向 Slack 驗證憑證，成功後 Bot 就會啟用</td></tr></tbody></table>

1. 在「連線設定」視窗複製 Manifest，再點擊「開啟 Slack API」。
2. 在 Slack API 網站點擊 **Create New App**，選擇 **From a manifest**。
3. 選擇要安裝的 Workspace，貼上 Manifest，建立 App 並安裝到 Workspace。
4. 在 Slack App 的 **OAuth & Permissions** 複製 Bot User OAuth Token（以 `xoxb-` 開頭），在 **Basic Information** 的 **App Credentials** 複製 Signing Secret。
5. 回到 AI Studio，把兩個憑證填入「連線設定」視窗，點擊「儲存」。
6. 在 Slack 私訊 Bot，或在頻道輸入 `/invite @Bot 名稱` 把 Bot 加進頻道，再 @Bot 發問，確認會收到回覆。

### 連接 Microsoft Teams

<figure><img src="../.gitbook/assets/bot-teams.jpg" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>Azure Portal 與訊息端點</td><td>開啟 Azure Portal，並複製要填到 Azure Bot 的訊息端點</td></tr><tr><td>2</td><td>憑證</td><td>填入應用程式（用戶端）ID、用戶端密碼與目錄（租用戶）ID</td></tr><tr><td>3</td><td>儲存</td><td>儲存時會驗證憑證，成功後 Bot 就會啟用</td></tr><tr><td>4</td><td>安裝 App</td><td>憑證驗證成功後，下載 App 套件，再上傳到 Teams</td></tr></tbody></table>

1. 在「連線設定」視窗點擊「開啟 Azure Portal」，建立一個 Azure Bot，類型選擇單一租用戶。
2. 在 Azure Bot 的「設定」，把訊息端點改成「連線設定」視窗中的網址，並記下 Microsoft App ID 與目錄（租用戶）ID。
3. 到 **Entra ID → 應用程式註冊**，開啟這個應用程式，在「憑證與祕密」建立用戶端密碼。請複製密碼的「值」，不是「祕密識別碼」。
4. 在 Azure Bot 的「頻道」加入 Microsoft Teams。
5. 回到 AI Studio，填入三個憑證，點擊「儲存」。
6. 點擊「下載 App 套件」。
7. 在 Teams 依序點擊 **應用程式 → 管理您的應用程式 → 上傳應用程式 → 上傳自訂應用程式**，選擇剛才下載的檔案，再把 Bot 加入聊天或團隊。
8. 在 Teams 私訊 Bot，或在頻道 @Bot 發問，確認會收到回覆。

### 連接 LINE

<figure><img src="../.gitbook/assets/bot-line.jpg" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>LINE Developers 與訊息端點</td><td>開啟 LINE Developers，並複製要填到 Webhook URL 的訊息端點</td></tr><tr><td>2</td><td>憑證</td><td>填入 Channel secret 與 Channel access token</td></tr><tr><td>3</td><td>儲存</td><td>儲存時會驗證憑證，成功後 Bot 就會啟用</td></tr></tbody></table>

1. 在 LINE Official Account Manager 建立官方帳號，並啟用 Messaging API。
2. 在 AI Studio 的「連線設定」視窗點擊「開啟 LINE Developers」，進入這個帳號的 **Messaging API** 頁籤。
3. 把 Webhook URL 設為視窗中的訊息端點，並開啟 **Use webhook**。
4. 要在群組使用時，開啟 **Allow bot to join group chats**。
5. 關閉「自動回應訊息」。沒有關閉時，使用者會同時收到 LINE 的罐頭回覆。
6. 在 **Basic settings** 複製 Channel secret，在 **Messaging API** 產生並複製 Channel access token（long-lived）。
7. 回到 AI Studio，填入兩個憑證，點擊「儲存」。
8. 儲存成功後，再回到 LINE Developers 點擊 Webhook URL 的 **Verify**。
9. 用 LINE 傳訊息給官方帳號，確認會收到回覆。

> 注意：Agent 超過約一分鐘才回覆時，LINE 會改用推播傳送，並消耗官方帳號每月的訊息額度。

## 管理 Bot

### 更換憑證

點擊 Bot 名稱或該列的「連線設定」，填入新的憑證後儲存。沒有要更換的欄位留空，會沿用原本的憑證。已停用的 Bot 更換憑證後，仍然維持停用。

> 注意：只有 Bot 的建立者或 Agent 管理員，可以更換憑證與修改通知目的地。

### 檢查連線

點擊該列的「檢查連線」，系統會向平台確認憑證是否還能使用。開啟「連線設定」或「編輯」視窗時，系統也會自動檢查。

| 顯示的結果                | 說明                  |
| -------------------- | ------------------- |
| 連線正常                 | 憑證可以使用              |
| 連線正常，最後錯誤會在下次送出成功後清除 | 憑證可以使用，清單上的錯誤是之前留下的 |
| 憑證已失效                | 請到「連線設定」重新填入憑證      |
| 無法連到平台，原本的錯誤保留，請稍後再試 | AI Studio 暫時連不到平台   |
| 剛檢查過，請稍後再試           | 同一個 Bot 30 秒內只能檢查一次 |

### 設定通知目的地 <a href="#she-ding-tong-zhi-mu-di-di" id="she-ding-tong-zhi-mu-di-di"></a>

通知目的地是 Bot 可以主動推送訊息的頻道或私訊。設定好之後，排程就能把執行結果傳到這些地方，例如每天早上把良率摘要傳到「生產會報」頻道。每個 Bot 最多可以設定 20 個。

{% hint style="warning" %}
**待補圖**：Agent 設定頁 → 整合 → Bot，在已連線並啟用的 Slack Bot 點擊「編輯」，捲到通知目的地，標註 1「從 Slack 選擇頻道或私訊」、2「加入所選頻道」、3「目的地名稱」、4「傳送測試訊息」
{% endhint %}

1. 先讓對話出現在清單中：
   * **Slack**：在頻道輸入 `/invite @Bot 名稱`，或私訊 Bot 一次。
   * **Teams、LINE**：在頻道或群組 @Bot 一次，或私訊 Bot 一次。
2. 點擊該列的「編輯」。Bot 要先完成連線設定並啟用，才能挑選對話。
3. 選擇頻道或私訊，可以一次選多個，再點擊「加入所選頻道」。
4. 視需要修改目的地的名稱，名稱不可重複。建立排程的人會看到這個名稱。
5. 點擊「傳送測試訊息」，確認訊息送得到。
6. 點擊「儲存」。

頻道在平台上改名後，會顯示「平台上的名稱已變更」，可以選擇「改用新名稱」或「保留原名」。

設定完成後，到排程的通知設定選擇目的地，詳見[排程](../gong-zuo-zhi-nan/pai-cheng.md#cong-pai-cheng-guan-li-ye-mian-jian-li)。

### 補上 Slack 權限

Slack App 缺少權限時，「編輯」視窗會顯示警告並列出缺少的項目。點擊「查看權限清單」可查看所有權限的用途：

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

缺少 `channels:read` 或 `groups:read`、暫時無法補上時，可以點擊「+」手動輸入頻道 ID（以 C 開頭）。

### 停用或刪除 Bot

* **停用**：在「編輯」視窗關閉「啟用」，或在清單勾選後批次停用。停用後 Bot 不會回覆，設定會保留。
* **刪除**：刪除後，傳給這個 App 的訊息不再回覆。Slack、Teams 或 LINE 上的 App 不會一起刪除，不再使用時請到平台另外處理。

> 注意：同一個平台 App 同時只能有一個啟用中的 Bot 連線。

## Bot 發生錯誤時

Bot 變成錯誤狀態時，建立者會收到標題為「Bot 串接發生錯誤：名稱」的系統通知。同一個 Bot 的同一種錯誤，24 小時內只通知一次。只影響單一頻道的錯誤不會通知，請查看清單的「最後錯誤」。

| 常見的最後錯誤          | 處理方式                      |
| ---------------- | ------------------------- |
| 憑證已失效            | 到「連線設定」重新輸入憑證             |
| Slack App 缺少必要權限 | 依上方「補上 Slack 權限」處理        |
| LINE 本月推播額度已用完   | 等下個月額度恢復，或升級 LINE 官方帳號的方案 |
| Bot 不在這個頻道或對話中   | 先把 Bot 加入該頻道或對話           |
| 找不到頻道或對話         | 確認頻道是否已刪除，再重新選擇通知目的地      |
| 頻道已封存            | 改用其他頻道，或在平台解除封存           |

在平台上發問的人，遇到問題時會收到以下訊息：

| 使用者收到的訊息                     | 原因與處理                         |
| ---------------------------- | ----------------------------- |
| 目前使用量已達上限，請聯絡此服務的管理者         | Bot 建立者的配額已用完，請洽系統管理員         |
| 此服務目前無法使用這個 Agent，請聯絡此服務的管理者 | Bot 建立者沒有這個 Agent 的使用權限       |
| 這則訊息處理時間過長，請稍後再試             | Agent 執行太久或排隊太久，請稍後再問一次       |
| 目前無法處理這則訊息，請稍後再試             | 其他錯誤。一直出現時，請 Bot 的管理者查看「最後錯誤」 |

## 常見問題

<details>

<summary>在頻道裡發問，Bot 沒有回覆</summary>

請依序確認：訊息有 @Bot、Bot 已加入這個頻道、清單上的狀態是啟用。都沒有問題時，點擊「檢查連線」，並查看「最後錯誤」。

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

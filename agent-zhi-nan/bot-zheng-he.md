---
description: >-
  把 Agent 接到 Slack、Microsoft Teams 或 LINE
  的完整步驟，並用「設備維修助手」案例說明怎麼讓同事提問，以及在良率過低時自動通知。
---

# Bot 整合

把做好的 Agent 變成 Slack、Microsoft Teams 或 LINE 上的 Bot，同事在平常用的通訊軟體裡就能提問，不需要 AI Studio 帳號。Agent 也能主動把排程結果或通知送到指定的頻道。

這一頁說明各平台的連線步驟與使用案例。Bot 建立後的管理，例如更換憑證、設定通知目的地、查看呼叫紀錄、停用與刪除，請參照[整合 - Bot](zheng-he.md#bot)。

第一次使用時，建議依序閱讀：

1. 先看[開始前要知道的事](bot-zheng-he.md#quan-xian-yu-zi-liao)與[選擇平台](bot-zheng-he.md#xuan-ping-tai)。
2. 依平台完成連線：[接到 Slack](bot-zheng-he.md#jie-dao-slack)、[接到 Microsoft Teams](bot-zheng-he.md#jie-dao-teams)、[接到 LINE](bot-zheng-he.md#jie-dao-line)。
3. 跟著[案例：設備維修助手](bot-zheng-he.md#an-li)試一次提問與自動通知。

## 開始前要知道的事 <a href="#quan-xian-yu-zi-liao" id="quan-xian-yu-zi-liao"></a>

* **Bot 以建立者的身分回答。** 不論誰提問，都套用 Bot 建立者的權限，Token 用量也算在建立者身上。
* **能傳訊息給 Bot 的人都用得到。** 請只接適合這些人看的資料，不要用能讀到機密資料的 Agent。
* **只處理文字。** Bot 不讀圖片與檔案。
* **AI Studio 要能從網際網路連到。** 平台會把訊息送到 AI Studio 的對外網址，不確定時請洽系統管理員。

需要的權限：

| 要做的事                      | 需要的權限              |
| ------------------------- | ------------------ |
| 建立、改名、啟用、停用、刪除 Bot，查看呼叫紀錄 | 這個 Agent 的編輯權限     |
| 更換憑證、修改通知目的地              | Bot 建立者或 Agent 管理員 |
| 在平台上建立 App 或官方帳號          | 依平台而定，請看各平台的「事前準備」 |

## 選擇平台 <a href="#xuan-ping-tai" id="xuan-ping-tai"></a>

|          | Slack                | Microsoft Teams             | LINE                 |
| -------- | -------------------- | --------------------------- | -------------------- |
| 適合       | 辦公室同事                | 辦公室同事                       | 現場人員                 |
| 誰能使用     | 同一個 Workspace 的人     | 同一個組織（租用戶）的人                | **任何加好友的人**          |
| 在頻道或群組提問 | 要 @Bot               | 要 @Bot                      | 要 @Bot（@All 不會回）     |
| 一段對話的範圍  | 私訊一段；頻道中每個討論串一段      | 私訊、群組聊天各一段；頻道中每則貼文一段        | 1 對 1 一段；整個群組共用一段    |
| 處理中的提示   | 有                    | 私訊與群組有，頻道沒有                 | 1 對 1 有（手機上看得到），群組沒有 |
| 回答格式     | 保留粗體、清單等格式           | 保留粗體、清單等格式                  | 純文字                  |
| 平台費用     | —                    | —                           | 較慢的回答與主動通知會扣每月訊息額度   |
| 需要誰協助    | 可能需要 Slack 管理員核准 App | 通常需要 IT 協助 Azure 與 Teams 權限 | 官方帳號的擁有者             |

同一個 Agent 可以接多個 Bot。選通知對象的選單只顯示 Bot 名稱，不顯示平台，所以接多個平台時，請在 Bot 名稱帶上平台名，例如：

```
Equipment Assistant (Slack)
Equipment Assistant (Teams)
Equipment Assistant (LINE)
```

## 接到 Slack <a href="#jie-dao-slack" id="jie-dao-slack"></a>

完成這一段後，同事可以在 Slack 頻道 @Bot 提問，或直接私訊 Bot。Bot 會回在該則訊息的討論串裡，不會洗版頻道。

### Slack 事前準備

| 需要什麼                            | 找誰                           |
| ------------------------------- | ---------------------------- |
| 這個 Agent 的編輯權限                  | Agent 管理員                    |
| 在 Slack Workspace 建立與安裝 App 的權限 | Slack 管理員。公司若限制安裝 App，要先申請核准 |
| AI Studio 能從網際網路連到              | AI Studio 系統管理員              |

> 注意：同一個 Workspace 的人都能使用這個 Bot，並以你的權限取得回答。請先看[開始前要知道的事](bot-zheng-he.md#quan-xian-yu-zi-liao)。

### Slack 步驟 1：建立 Bot

1. 依[整合 - 建立 Bot](zheng-he.md#jian-li-bot)的步驟建立一個 Bot，「平台」選擇 Slack，名稱例如 `Equipment Assistant (Slack)`。
2. 建立後會開啟「連線設定」視窗，分成三步：「選擇 Workspace」、「建立並安裝」、「填入憑證」。

### Slack 步驟 2：建立並安裝 App

需要的設定 AI Studio 都已填好，不用自己設定權限與事件。

<figure><img src="../.gitbook/assets/v210-bot-slack-create-app.jpg" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/bot-slack-new-app.png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>在 Slack 建立 App</td><td>開啟 Slack 的建立畫面</td></tr><tr><td>2</td><td>Workspace</td><td>選擇要安裝的工作空間</td></tr><tr><td>3</td><td>Next</td><td>前往下一步</td></tr></tbody></table>

1. 在「連線設定」點擊「在 Slack 建立 App」。你會看到 Slack 的建立畫面。
2. 在 Workspace 選擇要安裝的工作空間，點擊 Next。
3. 確認摘要，點擊 Create and Install。
4. 在授權頁點擊「允許」。App 就會裝進 Workspace。

「在 Slack 建立 App」無法自動帶入設定時，可以點擊「複製 Manifest」，到 Slack API 網站選擇 **Create New App → From a manifest**，貼上後建立 App。

### Slack 步驟 3：貼上憑證

<figure><img src="../.gitbook/assets/v210-bot-credentials-slack.jpg" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>Bot User OAuth Token</td><td>Bot 的存取權杖</td></tr><tr><td>2</td><td>Signing Secret</td><td>用來確認訊息真的來自 Slack</td></tr><tr><td>3</td><td>儲存</td><td>驗證並儲存憑證，成功後 Bot 就會啟用</td></tr></tbody></table>

1. 回到 AI Studio 的「連線設定」，前往「填入憑證」。
2.  從 Slack App 的設定頁複製兩個值，貼到對應欄位：

    | 欄位                   | 在 Slack App 設定頁的位置                                      |
    | -------------------- | ------------------------------------------------------- |
    | Bot User OAuth Token | OAuth & Permissions → Bot User OAuth Token，以 `xoxb-` 開頭 |
    | Signing Secret       | Basic Information → App Credentials → Signing Secret    |
3. 點擊「儲存」。你會看到「Bot 已啟用」，清單上的狀態變成綠色。

> 注意：這兩個值等同密碼，請不要貼到對話、文件或截圖中。儲存後 AI Studio 不會再顯示原文。

### Slack 步驟 4：邀請 Bot 進頻道

1.  在要使用的頻道輸入下面的指令，把名稱換成你的 Bot：

    ```
    /invite @Equipment Assistant
    ```

    這裡用的是 Slack 上看到的 App 名稱，示範是 `Equipment Assistant`；沒改過的話，會跟建立 Bot 時填的名稱一樣。

    你會看到 Bot 已加入頻道的訊息。
2.  @Bot 問一個問題：

    ```
    Line 3 出現 E-204，要怎麼處理？
    ```

    你會看到處理中的提示，接著 Bot 回在這則訊息的討論串。
3. 其他要使用 Bot 的頻道，也各做一次邀請。

連線完成了。想用案例試一次，請接著看[案例步驟 3：技術員提問](bot-zheng-he.md#ti-wen)。

### Slack 的使用方式

* **每個討論串是一段對話。** 在同一個討論串追問，Bot 記得前文；在頻道另發一則訊息，就是新的對話。
* **頻道中要 @Bot 才會回**，在討論串追問時也請 @Bot。
* **私訊不用 @。** 整個私訊是同一段對話，換題目時請先送出[「重新開始」](bot-zheng-he.md#ti-wen)。

### Slack 問題排除 <a href="#slack-wen-ti" id="slack-wen-ti"></a>

#### Slack Bot 沒有回覆

* 顯示「Bot 已啟用」但傳訊息沒有回，多半是 Signing Secret 貼錯。儲存時無法檢查這個值，請重新複製後再貼一次。
* 確認 Bot 已在頻道裡，沒有的話用 `/invite` 邀請。
* 其他原因請看[問題排除](bot-zheng-he.md#wen-ti-pai-chu)。

#### 儲存時顯示「Slack 不接受這個 Token，請重新複製後再貼上。」

確認貼的是 Bot User OAuth Token，而且 App 已經安裝到 Workspace。

#### 私訊對象只顯示 ID <a href="#ming-cheng-xian-shi-id" id="ming-cheng-xian-shi-id"></a>

「編輯 Bot」會顯示「私訊對象的名字需要 users:read 權限，目前只顯示使用者 ID」。請依[整合 - 補上 Slack 權限](zheng-he.md#bu-shang-slack-quan-xian)加入 `users:read`。

## 接到 Microsoft Teams <a href="#jie-dao-teams" id="jie-dao-teams"></a>

完成這一段後，同事可以在 Teams 私訊 Bot，或在群組聊天與團隊頻道 @Bot 提問。

<figure><img src="../.gitbook/assets/bot-teams-channel-answer.png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="260">畫面內容</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td><code>What does alarm E-310 mean, and what should I check first?</code></td><td>在頻道 @Bot 提問：E-310 警報是什麼意思、要先檢查什麼</td></tr><tr><td>2</td><td><code>E-310: Film feed jam</code></td><td>Bot 回在同一則貼文底下，說明 E-310 是薄膜進料卡住，並列出安全注意事項與處理步驟</td></tr></tbody></table>

@Bot 時用的是 Teams 上看到的 App 名稱，示範是 `Equipment Assistant`；沒改過的話，會跟建立 Bot 時填的名稱一樣。

### Teams 事前準備

Teams 的設定橫跨 Azure 與 Teams，建議先把這張表交給 IT 確認。

| 需要什麼                          | 用在哪裡   | 找誰              |
| ----------------------------- | ------ | --------------- |
| 這個 Agent 的編輯權限                | 步驟 1   | Agent 管理員       |
| 在 Azure 訂用帳戶建立資源的權限，以及可用的資源群組 | 步驟 2   | IT 或 Azure 管理員  |
| 為應用程式新增用戶端密碼的權限               | 步驟 4   | IT 或 Azure 管理員  |
| 在 Teams 上傳自訂應用程式的權限           | 步驟 5、6 | IT 或 Teams 管理員  |
| AI Studio 能從網際網路連到            | 步驟 3   | AI Studio 系統管理員 |

> 注意：同一個組織的人都可能使用這個 Bot，並以你的權限取得回答。請先看[開始前要知道的事](bot-zheng-he.md#quan-xian-yu-zi-liao)。

### Teams 步驟 1：建立 Bot

1. 依[整合 - 建立 Bot](zheng-he.md#jian-li-bot)的步驟建立一個 Bot，「平台」選擇 Microsoft Teams，名稱例如 `Equipment Assistant (Teams)`。
2. 建立後會開啟「連線設定」視窗，分成四步：「建立 Azure Bot」、「設定端點與頻道」、「填入憑證」、「安裝 App」。

### Teams 步驟 2：建立 Azure Bot

<figure><img src="../.gitbook/assets/bot-azure-review-create.png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>Pricing tier</td><td>計價方案</td></tr><tr><td>2</td><td>Type of App</td><td>應用程式類型，選 Single Tenant（單一租用戶）</td></tr><tr><td>3</td><td>Creation type</td><td>建立方式，選 Create new Microsoft App ID</td></tr><tr><td>4</td><td>建立</td><td>建立 Azure Bot</td></tr></tbody></table>

1. 在「連線設定」點擊「開啟 Azure Portal」。你會看到 Create an Azure Bot 頁面。
2. 填寫 Bot handle，並選擇訂用帳戶與資源群組。
3.  確認下列設定：

    | 欄位            | 選擇                           |
    | ------------- | ---------------------------- |
    | Pricing tier  | 依需求選擇。預設是 Standard，示範改成 Free |
    | Type of App   | Single Tenant                |
    | Creation type | Create new Microsoft App ID  |
4. 前往「檢閱 + 建立」，確認內容後點擊「建立」。你會看到部署成功的通知。
5. 點擊「前往資源」，開啟剛建立的 Azure Bot。

### Teams 步驟 3：設定端點與頻道

<figure><img src="../.gitbook/assets/bot-azure-configuration.png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>組態</td><td>在左側選單開啟這一頁</td></tr><tr><td>2</td><td>訊息端點</td><td>貼上 AI Studio 提供的網址</td></tr><tr><td>3</td><td>Microsoft App ID</td><td>App ID 與旁邊的「管理密碼」，步驟 4 會用到</td></tr><tr><td>4</td><td>應用程式租用戶識別碼</td><td>步驟 4 會用到</td></tr><tr><td>5</td><td>套用</td><td>儲存這一頁的設定</td></tr></tbody></table>

1. 回到 AI Studio 的「連線設定」，點擊「下一步」，複製「訊息端點」。
2. 在 Azure Bot 左側選單點擊「組態」，把網址貼到「訊息端點」，點擊「套用」。你會看到「已儲存 設定」的通知。
3. 在左側選單點擊「頻道」，選擇 Microsoft Teams。
4. 閱讀服務條款，由有權代表公司同意的人勾選後點擊 Agree。
5. 選擇 Microsoft Teams Commercial (most common)，點擊 Apply。
6. 回到「頻道」。你會看到 Microsoft Teams 的狀態是 Healthy。

### Teams 步驟 4：貼上憑證

<figure><img src="../.gitbook/assets/v210-bot-credentials-teams.jpg" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>應用程式（用戶端）ID</td><td>貼上 Microsoft App ID</td></tr><tr><td>2</td><td>用戶端密碼</td><td>貼上用戶端密碼的「值」</td></tr><tr><td>3</td><td>目錄（租用戶）ID</td><td>貼上應用程式租用戶識別碼</td></tr><tr><td>4</td><td>儲存</td><td>驗證並儲存憑證，成功後 Bot 就會啟用</td></tr></tbody></table>

1. 在 AI Studio 的「連線設定」前往「填入憑證」。
2.  從 Azure Bot 的「組態」頁取得三個值：

    | 欄位          | 位置                                 |
    | ----------- | ---------------------------------- |
    | 應用程式（用戶端）ID | 組態 → Microsoft App ID              |
    | 用戶端密碼       | Microsoft App ID 旁的「管理密碼」→ 新增用戶端密碼 |
    | 目錄（租用戶）ID   | 組態 → 應用程式租用戶識別碼                    |
3. 用戶端密碼請複製「值」，不是「祕密識別碼」。「值」只會出現一次，離開 Azure 頁面前先貼到 AI Studio。
4. 點擊「儲存」。你會看到憑證驗證成功，Bot 變成啟用。

> 注意：用戶端密碼有到期日，過期後 Bot 就無法回覆。請記下到期日，到期前產生新密碼，由 Bot 建立者或 Agent 管理員到「連線設定」更新。

### Teams 步驟 5：安裝到自己的 Teams <a href="#an-zhuang-app" id="an-zhuang-app"></a>

<figure><img src="../.gitbook/assets/bot-teams-upload-app.png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>上傳應用程式</td><td>在「管理您的應用程式」左上方</td></tr><tr><td>2</td><td>上傳自訂應用程式</td><td>選這個，再選 zip 檔</td></tr></tbody></table>

1. 在「連線設定」的「安裝 App」點擊「下載 App 套件」，憑證儲存後才能下載。你會得到一個 zip 檔，不用解壓縮。請留著，加入群組與團隊時還會用到。
2. 開啟 Teams，點擊左側的「應用程式」，再點擊「管理您的應用程式」。
3. 點擊「上傳應用程式」，選擇「上傳自訂應用程式」，再選剛才的 zip 檔。不要選「將應用程式提交給您的組織」，那是送交 IT 審核的流程。
4. 你會看到 App 的介紹視窗，點擊「新增」。
5.  看到「成功新增!」後，點擊「開啟」，私訊 Bot：

    ```
    E-204 警報要怎麼處理？
    ```

    你會看到輸入中的提示，接著收到回答。

沒有「上傳自訂應用程式」時，代表組織關閉了這項功能，請洽 Teams 管理員。

### Teams 步驟 6：加入群組與團隊 <a href="#jia-ru-qun-zu-yu-tuan-dui" id="jia-ru-qun-zu-yu-tuan-dui"></a>

自訂 App 在群組與團隊裡**搜尋不到**。要在每個群組或團隊的應用程式管理，再上傳一次同一個 zip 檔。

#### 加入群組聊天

1. 開啟群組聊天，點擊右上角的成員圖示，選擇「新增代理程式」。
2. 點擊「管理您的應用程式」，再點擊「上傳應用程式」。
3. 選擇「上傳自訂應用程式」與同一個 zip 檔。
4. 點擊「新增」。
5. 在群組 @Bot 問一個問題，確認有回覆。

#### 加入團隊

<figure><img src="../.gitbook/assets/bot-teams-select-channel.png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>選取頻道</td><td>選擇要使用 Bot 的頻道</td></tr><tr><td>2</td><td>開始</td><td>點擊後才算加入</td></tr></tbody></table>

1. 在團隊名稱旁開啟更多選項，選擇「管理團隊」，切換到「應用程式」。
2. 點擊「上傳應用程式」，選擇「上傳自訂應用程式」與同一個 zip 檔。
3. 點擊「新增」。你會看到「選擇要使用應用程式的位置。」
4. 選擇頻道，點擊「開始」。**點擊「開始」才算完成**；點到視窗外會直接關閉，App 不會加入。
5. 在頻道 @Bot 問一個問題，確認回答出現在同一則貼文底下。

連線完成了。想用案例試一次，請接著看[案例步驟 3：技術員提問](bot-zheng-he.md#ti-wen)。

### Teams 的使用方式

* **群組與頻道要 @Bot** 才會回，私訊不用。
* **頻道裡沒有「思考中」提示。** 送出後請稍等，回答會出現在同一則貼文底下。私訊與群組會顯示輸入中。
* **頻道中每則貼文是一段對話。** 要接續前文，請在同一則貼文底下回覆並 @Bot。群組聊天則整個群組是一段對話。
* **頻道改名最多 7 天才會反映**在 AI Studio 的通知目的地，不影響通知送達。

### Teams 問題排除 <a href="#teams-wen-ti" id="teams-wen-ti"></a>

#### 儲存憑證時三個欄位一起標紅

你會看到每個欄位都顯示「Microsoft 不接受這組憑證，請確認這個欄位。」Microsoft 不會指出是哪一個錯，所以三個欄位會一起標示。最常見的是用戶端密碼貼成「祕密識別碼」，請重新複製「值」。這次輸入的內容不會存進去，原本可用的憑證不受影響。

#### Teams Bot 沒有回覆

* 確認 Azure Bot「組態」的「訊息端點」與 AI Studio 顯示的網址完全相同，而且點過「套用」。
* 確認 Azure Bot 的「頻道」中，Microsoft Teams 的狀態是 Healthy。
* 在群組或團隊沒有回覆時，確認 App 已加入該群組或團隊。加入團隊時要點擊「開始」。
* 其他原因請看[問題排除](bot-zheng-he.md#wen-ti-pai-chu)。

#### 在群組或團隊找不到 App

這是正常的，自訂 App 搜尋不到。請照[Teams 步驟 6](bot-zheng-he.md#jia-ru-qun-zu-yu-tuan-dui)再上傳一次 zip 檔。

## 接到 LINE <a href="#jie-dao-line" id="jie-dao-line"></a>

完成這一段後，現場人員可以在 LINE 直接問官方帳號，或在群組 @Bot 提問。

> 注意：**任何加好友的人都能問這個 Bot**，而且以你的權限取得回答，用量也算在你身上。LINE 沒有公司或組織的限制，請只接可以公開的資料，**不要接內部資料**。

### LINE 事前準備

| 需要什麼                                | 找誰                 |
| ----------------------------------- | ------------------ |
| 這個 Agent 的編輯權限                      | Agent 管理員          |
| LINE 官方帳號與它的管理權限。還沒有時先建立一個          | 官方帳號的擁有者，通常是行銷或 IT |
| 決定要用哪個服務提供者（Provider），選定後不能改        | 官方帳號的擁有者           |
| AI Studio 能從網際網路以 HTTPS 連到，且不能用自簽憑證 | AI Studio 系統管理員    |

第一次使用官方帳號後台時，會出現兩頁同意畫面：「同意我們使用您的資訊」與「LINE官方帳號使用條款更新啟事」。請由帳號擁有者自己閱讀並確認。

### LINE 步驟 1：建立 Bot

1. 依[整合 - 建立 Bot](zheng-he.md#jian-li-bot)的步驟建立一個 Bot，「平台」選擇 LINE，名稱例如 `Equipment Assistant (LINE)`。
2. 建立後會開啟「連線設定」視窗，分成四步：「啟用 Messaging API」、「填入憑證」、「設定 Webhook」、「關閉自動訊息」。

在這裡填的 Bot 名稱只在 AI Studio 裡辨識用。同事在 LINE 上看到的是官方帳號的名稱，要到 LINE 官方帳號後台設定。

### LINE 步驟 2：啟用 Messaging API

1. 在「連線設定」點擊「開啟 LINE 官方帳號後台」，選擇要使用的官方帳號。
2. 點擊右上角的「設定」，在左側選單點擊「Messaging API」，再點擊啟用 Messaging API 的按鈕。
3. 選擇服務提供者，或建立新的。閱讀「LINE官方帳號API服務條款」後點擊「同意」。
4. 你會看到「請注意，一旦與提供者連動即無法變更或解除。」確認服務提供者正確，再點擊「確定」，Messaging API 就會啟用。

### LINE 步驟 3：貼上憑證

<figure><img src="../.gitbook/assets/v210-bot-credentials-line.jpg" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>Channel secret</td><td>用來確認訊息真的來自 LINE</td></tr><tr><td>2</td><td>Channel access token</td><td>Bot 送出訊息用的權杖</td></tr><tr><td>3</td><td>儲存</td><td>驗證並儲存憑證，成功後 Bot 就會啟用</td></tr></tbody></table>

1. 在 AI Studio 的「連線設定」點擊「下一步」，前往「填入憑證」。
2.  取得兩個值，貼到對應欄位：

    | 欄位                   | 位置                                                                          |
    | -------------------- | --------------------------------------------------------------------------- |
    | Channel secret       | 官方帳號後台 → 設定 → Messaging API → Channel secret                                |
    | Channel access token | LINE Developers → Messaging API → Channel access token (long-lived) → Issue |
3. 點擊「儲存」。你會看到憑證驗證成功，Bot 變成啟用。

> 注意：Channel secret 只檢查格式。貼成別的 32 碼值也存得進去，但會收不到訊息，所以一定要做下一步的 Verify。

### LINE 步驟 4：設定 Webhook <a href="#she-ding-webhook" id="she-ding-webhook"></a>

<figure><img src="../.gitbook/assets/bot-line-verify-success-2.png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>Webhook URL</td><td>貼上 AI Studio 的「訊息端點」</td></tr><tr><td>2</td><td>Verify</td><td>測試 LINE 能不能連到 AI Studio</td></tr><tr><td>3</td><td>Use webhook</td><td>要開啟，Bot 才收得到訊息</td></tr><tr><td>4</td><td>Success</td><td>出現這個訊息代表連線成功</td></tr></tbody></table>

1. 在「連線設定」的「設定 Webhook」複製「訊息端點」，再點擊「開啟 LINE Developers」。
2. 開啟這個官方帳號的 Messaging API 頁面，找到 Webhook settings。
3. 在 Webhook URL 貼上訊息端點，點擊 Update。
4. 開啟 Use webhook。
5. 點擊 Verify。你會看到 Success。

Verify 要在憑證儲存後才會成功。沒有出現 Success 時，請先確認 Channel secret 與網址。

### LINE 步驟 5：關閉自動訊息

沒有關閉時，使用者會同時收到 LINE 的罐頭回覆。

<figure><img src="../.gitbook/assets/bot-line-response-settings.png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>回應設定</td><td>在左側選單開啟這一頁</td></tr><tr><td>2</td><td>加入好友的歡迎訊息</td><td>關閉</td></tr><tr><td>3</td><td>自動回應訊息</td><td>關閉</td></tr></tbody></table>

1. 在官方帳號後台點擊「設定」，選擇「回應設定」。
2. 關閉「自動回應訊息」。
3. 關閉「加入好友的歡迎訊息」。
4. 回到 AI Studio 的「連線設定」，點擊「完成」。

### LINE 步驟 6：傳第一則訊息

1. 用 LINE 掃描 LINE Developers 的 Messaging API 頁面上的 QR code，把官方帳號加為好友。
2.  在 1 對 1 聊天輸入問題，不用 @：

    ```
    PK-300 出現 E-204，要怎麼處理？
    ```

    你會看到三個彩色圓點的載入動畫，表示 Bot 正在處理，接著收到純文字的回答。載入動畫只有在手機上看得到。

### LINE 步驟 7：邀請 Bot 進群組 <a href="#yao-qing-jin-qun-zu" id="yao-qing-jin-qun-zu"></a>

官方帳號預設不能加入群組，要先開啟。

<figure><img src="../.gitbook/assets/bot-line-account-settings.png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>帳號設定</td><td>在左側「設定」選單</td></tr><tr><td>2</td><td>接受邀請加入群組或多人聊天室</td><td>在「加入群組或多人聊天室」選擇這一項。LINE Developers 上對應的項目是 Allow bot to join group chats</td></tr></tbody></table>

1. 在官方帳號後台點擊「設定」，選擇「帳號設定」。
2. 在「加入群組或多人聊天室」選擇「接受邀請加入群組或多人聊天室」。
3. 在 LINE 群組邀請這個官方帳號加入。
4. 在群組輸入 `@`，選擇 Bot，再輸入問題。你會看到 Bot 回在群組裡。

連線完成了。想用案例試一次，請接著看[案例步驟 3：技術員提問](bot-zheng-he.md#ti-wen)。

### LINE 的使用方式

* **1 對 1 直接回，群組要 @Bot。** @All 不會觸發 Bot。
* **群組成員共用一段對話。** 別人剛問過的內容，Bot 也會當成前文。換題目前，請先在群組 @Bot 並輸入「重新開始」。
* **群組沒有載入動畫。** 送出後請稍等，不用重複發問。
* **回答是純文字**，不會有粗體等格式。
* **群組改名最多 7 天才會反映**在 AI Studio 的通知目的地，不影響通知送達。

### LINE 每月訊息額度 <a href="#mei-yue-e-du" id="mei-yue-e-du"></a>

LINE 官方帳號每月可主動送出的訊息數量，依帳號的方案而定。下列訊息會扣額度：

| 訊息                       | 是否扣額度                |
| ------------------------ | -------------------- |
| 50 秒內送出的回答               | 不扣。回答太長而分成多則時，第二則起會扣 |
| 超過 50 秒才送出的回答            | 扣                    |
| 排程結果、依條件通知、對話中要求的通知、測試訊息 | 扣                    |

節省額度的方法：

* 良率這類通知，寫明條件成立才送，不要每次都送。
* 在 Agent 的指令要求簡短回答，並移除用不到的工具，讓回答快一點。

額度用完時，主動通知與較慢的回答會送不出去。請等下個月恢復，或到 LINE 官方帳號升級方案。

### LINE 問題排除 <a href="#line-wen-ti" id="line-wen-ti"></a>

#### 儲存 LINE 憑證時欄位標紅

* **Channel secret：** 顯示「格式不正確，應為 32 個字元（0–9、a–f），請重新複製後再貼上。」時，請重新複製，注意不要多出空白。
* **Channel access token：** 顯示「LINE 不接受這個 Token，請重新複製後再貼上。」時，請到 LINE Developers 重新複製。

標紅時這次輸入的內容不會存進去，原本可用的憑證不受影響。

#### LINE Bot 沒有回覆

* 在 LINE Developers 點擊 Verify。沒有出現 Success 時，多半是 Channel secret 貼成別的值，或 Webhook URL 不正確。
* 確認 Use webhook 已開啟。
* 在群組中要 @Bot 本身，@All 不算，而且 @ 後面要有問題。
* 其他原因請看[問題排除](bot-zheng-he.md#wen-ti-pai-chu)。

#### 官方帳號無法加入群組

回到[LINE 步驟 7](bot-zheng-he.md#yao-qing-jin-qun-zu)，確認已選擇「接受邀請加入群組或多人聊天室」。

## 案例：設備維修助手 <a href="#an-li" id="an-li"></a>

這一段用「設備維修助手」從頭做一次：準備 Agent、讓技術員提問，再設定良率過低時自動通知。案例中的機台、文件與數字都是虛構的。

### 完成後的樣子

**技術員在頻道提問。** 包裝機跳出錯誤碼 `E-204`，技術員 @Bot 詢問，Bot 依設備 SOP 回覆處理步驟、備品料號與存放位置。

<figure><img src="../.gitbook/assets/bot-slack-thread-answer.png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="260">畫面內容</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td><code>@Equipment Assistant Line 3 shows E-204. What should I do?</code></td><td>技術員的提問：3 號線出現 E-204，該怎麼處理？</td></tr><tr><td>2</td><td><code>E-204: Sealing temperature too low</code></td><td>Bot 的回答：封口溫度過低，接著列出安全注意事項、處理步驟、預估時間與何時要往上通報</td></tr></tbody></table>

**良率過低時自動通知。** 排程每天早上檢查良率，低於 95% 才送訊息到產線的通知頻道，正常時不打擾。

<figure><img src="../.gitbook/assets/bot-slack-yield-alert.png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="260">畫面內容</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td><code>Production Alert — Line 3</code></td><td>3 號線的良率警示。<code>Yield: 93.2% (target 95%)</code> 表示良率 93.2%，低於目標 95%；接著列出主要不良是封口不牢（Weak seal），以及夜班出現 2 次 E-204 警報</td></tr></tbody></table>

### 案例步驟 1：準備 Agent <a href="#zhun-bei-agent" id="zhun-bei-agent"></a>

已經有現成的 Agent 時，可以直接跳到[案例步驟 2](bot-zheng-he.md#jie-dao-ping-tai)。

1.  把下面兩段內容各存成一個檔案，檔名為 `equipment-sop.md` 與 `production-daily-report.md`。

    ```markdown
    # PK-300 包裝機 SOP（虛構，僅供示範）

    ## 安全事項
    - 打開任何護罩前，先按緊急停止並切斷電源上鎖。
    - 只有受過訓練的技術員可以打開封口單元。
    - 有煙、焦味或人員受傷時，立即停工並通知班長。

    ## E-204：封口溫度過低
    意義：封口條低於 165 °C 超過 30 秒。正常範圍是 170 °C 到 185 °C。
    1. 停線，等目前的包裝離開。
    2. 在控制面板確認封口溫度設定為 178 °C。
    3. 等 5 分鐘讓封口條升溫。
    4. 溫度沒有上升時，切斷電源上鎖，檢查加熱器線材是否受損。
    5. 線材正常時，更換加熱棒（料號 HC-178）。
    6. 試包 10 包並檢查封口，再恢復生產。
    預估時間：設定問題 10 分鐘，更換加熱棒 40 分鐘。
    往上通報：同一班內警報出現兩次時，聯絡維修組長。

    ## 備品
    - 加熱棒，料號 HC-178，B 櫃第 2 層
    ```

    ```markdown
    # 生產日報：最近一個完整生產日（虛構，僅供示範）
    每條產線的良率目標都是 95%。

    | 產線 | 產量（包） | 不良（包） | 良率 | 主要不良 |
    |---|---|---|---|---|
    | Line 1 | 12,000 | 348 | 97.1% | 標籤歪斜 |
    | Line 2 | 11,500 | 414 | 96.4% | 標籤歪斜 |
    | Line 3 | 10,800 | 734 | 93.2% | 封口不牢 |

    備註：Line 3 夜班出現兩次 E-204 警報（封口溫度過低）。
    ```
2. 建立知識庫並匯入這兩個檔案，做法請參照[管理知識庫](../zhi-shi-ku-zhi-nan/guan-li-zhi-shi-ku.md)與[管理知識](../zhi-shi-ku-zhi-nan/guan-li-zhi-shi.md)。
3. 建立一個聊天 Agent，名稱填 `Equipment Assistant`，做法請參照[管理 Agent](guan-li-agent.md)。
4. 在 Agent 的[知識庫設定](liao-tian-agent.md#zhi-shi-ku)加入剛才的知識庫。
5.  在 Agent 的[推理參數](liao-tian-agent.md#tui-li-can-shu)切換到「指令」分頁，貼上這段指令後儲存：

    ```
    你是設備維修助手，協助產線技術員處理機台警報。
    - 只依知識庫的內容回答。查不到時直接說查不到，不要猜測步驟、料號或數字。
    - 回答警報時，依序說明：意義、安全事項、處理步驟、需要的備品與位置、何時要往上通報。
    - 句子簡短，用編號列出步驟。
    ```
6. 在「調試預覽」輸入「Line 3 出現 E-204，要怎麼處理？」你會看到 Bot 之後會給的回答，請先確認內容正確。

> 注意：示範把良率放在文件裡，內容不會自動更新。實際使用時，請改接自己的資料來源，例如資料庫或報表工具。

### 案例步驟 2：接到平台 <a href="#jie-dao-ping-tai" id="jie-dao-ping-tai"></a>

選一個平台，照該段做完再回來：

* [接到 Slack](bot-zheng-he.md#jie-dao-slack)
* [接到 Microsoft Teams](bot-zheng-he.md#jie-dao-teams)
* [接到 LINE](bot-zheng-he.md#jie-dao-line)

這個案例用到兩個頻道或群組，請先建好並把 Bot 加進去：

| 用途     | 示範名稱                |
| ------ | ------------------- |
| 技術員提問  | `line-support`      |
| 接收良率通知 | `production-alerts` |

完成後，「整合」的「Bot」分頁會列出這個 Bot，狀態為綠色。

### 案例步驟 3：技術員提問 <a href="#ti-wen" id="ti-wen"></a>

這一段可以直接轉給使用 Bot 的同事。

<figure><img src="../.gitbook/assets/bot-thread-reset.png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="260">畫面內容</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td><code>Which part do I need and where is it?</code></td><td>追問：需要哪個零件？放在哪裡？</td></tr><tr><td>2</td><td><code>Heater cartridge — part no. HC-178</code></td><td>加熱棒，料號 HC-178。Bot 記得前面談的是 E-204</td></tr><tr><td>3</td><td><code>!reset</code></td><td>清掉上下文，Bot 不會回覆這則訊息</td></tr><tr><td>4</td><td><code>I don't have any earlier messages from you in this conversation</code></td><td>Bot 表示這段對話沒有更早的訊息</td></tr></tbody></table>

1.  在 `line-support` 輸入 `@`，選擇 Bot，再輸入問題：

    ```
    Line 3 出現 E-204，要怎麼處理？
    ```

    你會看到 Bot 回覆 E-204 的意義與處理步驟。通常要等數十秒。
2.  接著追問，一樣要 @Bot。Slack 與 Teams 頻道請在同一個討論串或貼文底下追問：

    ```
    要換哪個零件？放在哪裡？
    ```

    你會看到 Bot 記得剛才談的是 E-204，回答加熱棒 `HC-178` 在 B 櫃第 2 層。
3.  要換題目時，先送出下列任一個指令，清掉前面的上下文：

    ```
    重新開始
    ```

    `新對話`、`!reset`、`!new` 的效果相同。整則訊息只能有指令本身；在頻道或群組要先 @Bot。

    **Bot 不會回覆確認**，也不會留下呼叫紀錄。直接問下一題即可。

私訊 Bot（LINE 為 1 對 1 聊天）時不用 @，直接輸入問題。

### 案例步驟 4：每天自動檢查良率 <a href="#liang-lv-tong-zhi" id="liang-lv-tong-zhi"></a>

#### 加入通知目的地

Bot 只能把通知送到事先加入的「通知目的地」。

1. 在 `production-alerts` @Bot 問一個問題，讓這個頻道出現在清單。Slack 頻道只要把 Bot 邀進頻道就會出現。
2. 依[整合 - 設定通知目的地](zheng-he.md#she-ding-tong-zhi-mu-di-di)的步驟，把 `production-alerts` 加入並儲存。
3. 重新開啟「編輯 Bot」，在這個目的地右側點擊「傳送測試訊息」。你會看到頻道收到一則測試訊息，視窗顯示「最近推送：已送達（測試）」。

#### 建立排程

<figure><img src="../.gitbook/assets/v210-bot-schedule-instruction.jpg" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>指令</td><td>寫明條件、要通知的內容，以及條件不成立時不要通知</td></tr><tr><td>2</td><td>通知目的地</td><td>用 <code>@</code> 選取的頻道，會變成標籤</td></tr></tbody></table>

1. 前往「工作 > 排程」，新增一個排程，Agent 選 `Equipment Assistant`，名稱填「良率警示」。各欄位的說明請參照[排程](../gong-zuo-zhi-nan/pai-cheng.md#cong-pai-cheng-guan-li-ye-mian-jian-li)。
2. 執行模式選「獨立模式」。
3.  在指令欄貼上：

    ```
    查看生產日報中 Line 3 的良率。低於 95% 時，把產線、良率和主要不良原因通知 #production-alerts；否則不要通知任何人。
    ```
4. 刪掉指令中的 `#production-alerts`，在同一個位置輸入 `@`，從選單選擇 `production-alerts`。你會看到它變成標籤，這樣不會因為同名而送錯。
5. 週期選「自訂」，在「AI輔助生成」輸入「每天早上 8 點」。你會在「預覽」看到接下來的執行時間。
6. 設定執行上限，至少要啟用一項。
7. **不要**在「通知」的「Bot」選頻道。那裡選的頻道每次執行都會收到結果，不會看條件。
8. 儲存排程。

#### 試跑一次

1. 在排程清單對「良率警示」點擊「執行」。Line 3 的良率是 93.2%，你會看到 `production-alerts` 收到警示。
2. 把指令中的 Line 3 改成 Line 1，儲存後再執行一次。Line 1 的良率是 97.1%，頻道不會收到訊息。
3. 試完把指令改回來。要檢查所有產線時，把「Line 3 的良率」改成「每條產線的良率」。

#### 每次執行都要送結果

想每天固定收到日報摘要，不看條件，就另外建立一個排程：在「通知」的「Bot」點擊「+」，從「選擇通知目的地」選單選擇頻道。選單的格式是「Bot 名稱 › 目的地」。

```
整理生產日報，每條產線一行，列出良率、產量與主要不良，並標出低於 95% 的產線。
```

兩種方式的差別：

|      | 指令中用 `@` 選頻道  | 「通知」的「Bot」選頻道        |
| ---- | ------------- | -------------------- |
| 何時送出 | Agent 判斷條件成立時 | 每次執行結束後              |
| 訊息內容 | Agent 撰寫的通知   | 排程名稱、執行時間與 Agent 的回答 |
| 適合   | 異常警示          | 日報、週報                |

### 案例步驟 5：把結論通知同事 <a href="#dui-hua-tong-zhi" id="dui-hua-tong-zhi"></a>

處理完問題後，可以在 AI Studio 的對話裡請 Agent 把結論送到頻道，不用切換到通訊軟體。

<figure><img src="../.gitbook/assets/v210-bot-mention-picker.jpg" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>頻道</td><td>已加入「通知目的地」的頻道，會列在 Bot 名稱底下</td></tr><tr><td>2</td><td>私訊</td><td>送給私訊過 Bot 的人</td></tr></tbody></table>

1.  在 Agent 的「調試預覽」輸入下面這段，最後輸入 `@`，從選單的「Bot · Bot 名稱」底下選擇 `line-support`：

    ```
    把「Line 3 的 E-204 已排除，更換加熱棒 HC-178，試包 10 包正常」通知
    ```
2. 送出訊息。你會看到頻道收到一則通知。

Agent 發布後，在工作空間與它對話時也可以這樣做。通知送出後無法從 AI Studio 收回，請先確認內容與頻道。

在 Slack 與 Teams 上也可以直接請 Bot 通知，但只能送到同一個 Bot 的通知目的地。LINE 上的對話不支援。

### 案例步驟 6：確認有沒有送到 <a href="#que-ren-song-da" id="que-ren-song-da"></a>

開啟排程的「日誌」，看「通知」欄。執行成功不代表通知有送到，兩者要分開看。

<figure><img src="../.gitbook/assets/v210-bot-schedule-log.jpg" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/v210-bot-delivery-results.jpg" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>通知</td><td>點擊可開啟「推送結果」</td></tr><tr><td>2</td><td>結果</td><td>這個目的地有沒有送到</td></tr><tr><td>3</td><td>原因</td><td>沒送到的原因，下方附錯誤碼</td></tr></tbody></table>

| 顯示   | 意思                       |
| ---- | ------------------------ |
| 已送達  | 所有目的地都收到                 |
| 部分失敗 | 有些目的地沒收到，後面的數字是「已送達數／總數」 |
| 送達失敗 | 全部沒收到                    |
| -    | 這次沒有送通知，例如條件不成立          |

點擊「送達失敗」或「部分失敗」，會開啟「推送結果」，列出每個目的地的結果與原因。條件式排程顯示「-」時，點擊標題可以看 Agent 為什麼判斷不用通知。

排程推送失敗不會自動重送。排除原因後，請再執行一次排程。

想查 Bot 每一次收發訊息的結果與原因，請到「Bot」分頁開啟「呼叫紀錄」，詳見[整合 - 查看呼叫紀錄](zheng-he.md#cha-kan-hu-jiao-ji-lu)。

### 換成你的情況

流程相同，只要換掉下面幾個地方：

| 情境     | 知識庫或資料來源    | 同事會問         | 通知條件     | 通知對象    |
| ------ | ----------- | ------------ | -------- | ------- |
| 品保異常   | 檢驗規範、不良處理流程 | 這種外觀不良可以放行嗎？ | 不良率超過標準  | 品保頻道    |
| 庫存不足   | 料件清單、庫存資料   | 這個料號還有多少？    | 庫存低於安全存量 | 採購頻道    |
| IT 服務台 | 常見問題、申請流程   | VPN 連不上怎麼辦？  | 未結案件超過期限 | IT 值班頻道 |

條件請寫成可以量化的句子，並寫明不成立時不要通知。以庫存為例：

```
查詢所有料件的庫存。低於安全存量時，把料號、目前庫存和安全存量通知採購頻道；都正常時不要通知任何人。
```

貼上後，把「採購頻道」換成用 `@` 選取的通知目的地。

## 問題排除 <a href="#wen-ti-pai-chu" id="wen-ti-pai-chu"></a>

平台專屬的問題，請先看該平台的「問題排除」。憑證失效、用量已達上限等其他狀況，請參照[整合 - Bot 發生錯誤時](zheng-he.md#bot-fa-sheng-cuo-wu-shi)。

<details>

<summary>Bot 沒有回覆</summary>

依序確認：

1. 在頻道或群組提問時有沒有 @Bot。LINE 的 @All 不算。
2. 送出的是不是「重新開始」這類指令。Bot 不會回覆這些指令。
3. 「整合」的「Bot」分頁中，這個 Bot 是不是啟用中。
4. Bot 是不是還在這個頻道或群組裡。
5. 查看「呼叫紀錄」。有這筆紀錄時，看「原因」；沒有紀錄時，代表訊息沒有送到 AI Studio，請依平台檢查憑證與網址：[Slack](bot-zheng-he.md#slack-wen-ti)、[Teams](bot-zheng-he.md#teams-wen-ti)、[LINE](bot-zheng-he.md#line-wen-ti)。

</details>

<details>

<summary>排程顯示「送達失敗」或「部分失敗」</summary>

點擊「通知」欄查看原因。常見的是「找不到頻道或對話，或 Bot 沒有權限存取，請確認目的地是否存在。」，通常是 Bot 被移出頻道。把 Bot 加回頻道後再執行一次排程，不用重設目的地。

原因是「這個目的地已從 Bot 移除，請重新選擇排程的通知目的地。」時，請編輯排程，重新選擇目的地。

</details>

<details>

<summary>名稱顯示成一串 ID，或還是舊名稱</summary>

* **Slack 私訊對象顯示 ID：** Slack App 缺少權限，處理方式請看[私訊對象只顯示 ID](bot-zheng-he.md#ming-cheng-xian-shi-id)。
* **Slack 頻道顯示 ID：** 確認 Bot 還在頻道裡，且 Bot 是啟用中，再重新開啟「編輯 Bot」。
* **頻道改名後仍是舊名稱：** Slack 約一分鐘後重新開啟視窗即可；Teams 與 LINE 最多 7 天才會反映。偵測到改名時，會顯示「平台上的名稱已變更」，可選擇「改用新名稱」或「保留原名」。

名稱沒更新不影響收發訊息。

</details>

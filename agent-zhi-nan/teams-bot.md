---
description: >-
  把 Agent 接到 Microsoft Teams：建立 Azure Bot、貼上憑證、上傳 App 套件，並加入群組與團隊。
---

# 接到 Microsoft Teams

完成這一頁後，同事可以在 Teams 私訊 Bot，或在群組聊天與團隊頻道 @Bot 提問。完整案例請看[通訊平台 Bot：設備維修助手](tong-xun-bot.md)。

<figure><img src="../.gitbook/assets/bot-teams-channel-answer.png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="260">畫面內容</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td><code>What does alarm E-310 mean, and what should I check first?</code></td><td>在頻道 @Bot 提問：E-310 警報是什麼意思、要先檢查什麼</td></tr><tr><td>2</td><td><code>E-310: Film feed jam</code></td><td>Bot 回在同一則貼文底下，說明 E-310 是薄膜進料卡住，並列出安全注意事項與處理步驟</td></tr></tbody></table>

@Bot 時用的是 Teams 上看到的 App 名稱，示範是 `Equipment Assistant`；沒改過的話，會跟步驟 1 填的名稱一樣。

## 事前準備

Teams 的設定橫跨 Azure 與 Teams，建議先把這張表交給 IT 確認。

| 需要什麼 | 用在哪裡 | 找誰 |
| --- | --- | --- |
| 這個 Agent 的編輯權限 | 步驟 1 | Agent 管理員 |
| 在 Azure 訂用帳戶建立資源的權限，以及可用的資源群組 | 步驟 2 | IT 或 Azure 管理員 |
| 為應用程式新增用戶端密碼的權限 | 步驟 4 | IT 或 Azure 管理員 |
| 在 Teams 上傳自訂應用程式的權限 | 步驟 5、6 | IT 或 Teams 管理員 |
| AI Studio 能從網際網路連到 | 步驟 3 | AI Studio 系統管理員 |

> 注意：同一個組織的人都可能使用這個 Bot，並以你的權限取得回答。請先看[開始前要知道的事](tong-xun-bot.md#quan-xian-yu-zi-liao)。

## 步驟 1：在 AI Studio 建立 Bot

<figure><img src="../.gitbook/assets/bot-create-teams.png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>名稱</td><td>輸入 Bot 的名稱，也是 Teams App 名稱的預設值</td></tr><tr><td>2</td><td>平台</td><td>選擇 Microsoft Teams</td></tr><tr><td>3</td><td>建立</td><td>建立 Bot，接著開啟「連線設定」視窗</td></tr></tbody></table>

1. 開啟 Agent，在功能選單點擊「整合」，選擇「Bot」分頁。
2. 點擊「建立」。你會看到「建立 Bot」視窗。
3. 輸入名稱，例如 `Equipment Assistant (Teams)`。這也是 Teams App 名稱的預設值，過長可能被截短。
4. 「平台」選擇 Microsoft Teams，點擊「建立」。你會看到「連線設定」視窗，分成四步：「建立 Azure Bot」、「設定端點與頻道」、「填入憑證」、「安裝 App」。

## 步驟 2：建立 Azure Bot

<figure><img src="../.gitbook/assets/bot-azure-review-create.png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>Pricing tier</td><td>計價方案</td></tr><tr><td>2</td><td>Type of App</td><td>應用程式類型，選 Single Tenant（單一租用戶）</td></tr><tr><td>3</td><td>Creation type</td><td>建立方式，選 Create new Microsoft App ID</td></tr><tr><td>4</td><td>建立</td><td>建立 Azure Bot</td></tr></tbody></table>

1. 在「連線設定」點擊「開啟 Azure Portal」。你會看到 Create an Azure Bot 頁面。
2. 填寫 Bot handle，並選擇訂用帳戶與資源群組。
3. 確認下列設定：

   | 欄位 | 選擇 |
   | --- | --- |
   | Pricing tier | 依需求選擇。預設是 Standard，示範改成 Free |
   | Type of App | Single Tenant |
   | Creation type | Create new Microsoft App ID |

4. 前往「檢閱 + 建立」，確認內容後點擊「建立」。你會看到部署成功的通知。
5. 點擊「前往資源」，開啟剛建立的 Azure Bot。

## 步驟 3：設定端點與頻道

<figure><img src="../.gitbook/assets/bot-azure-configuration.png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>組態</td><td>在左側選單開啟這一頁</td></tr><tr><td>2</td><td>訊息端點</td><td>貼上 AI Studio 提供的網址</td></tr><tr><td>3</td><td>Microsoft App ID</td><td>App ID 與旁邊的「管理密碼」，步驟 4 會用到</td></tr><tr><td>4</td><td>應用程式租用戶識別碼</td><td>步驟 4 會用到</td></tr><tr><td>5</td><td>套用</td><td>儲存這一頁的設定</td></tr></tbody></table>

1. 回到 AI Studio 的「連線設定」，點擊「下一步」，複製「訊息端點」。
2. 在 Azure Bot 左側選單點擊「組態」，把網址貼到「訊息端點」，點擊「套用」。你會看到「已儲存 設定」的通知。
3. 在左側選單點擊「頻道」，選擇 Microsoft Teams。
4. 閱讀服務條款，由有權代表公司同意的人勾選後點擊 Agree。
5. 選擇 Microsoft Teams Commercial (most common)，點擊 Apply。
6. 回到「頻道」。你會看到 Microsoft Teams 的狀態是 Healthy。

## 步驟 4：貼上憑證

<figure><img src="../.gitbook/assets/bot-credentials-teams.png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>應用程式（用戶端）ID</td><td>貼上 Microsoft App ID</td></tr><tr><td>2</td><td>用戶端密碼</td><td>貼上用戶端密碼的「值」</td></tr><tr><td>3</td><td>目錄（租用戶）ID</td><td>貼上應用程式租用戶識別碼</td></tr><tr><td>4</td><td>儲存</td><td>驗證並儲存憑證，成功後 Bot 就會啟用</td></tr></tbody></table>

1. 在 AI Studio 的「連線設定」前往「填入憑證」。
2. 從 Azure Bot 的「組態」頁取得三個值：

   | 欄位 | 位置 |
   | --- | --- |
   | 應用程式（用戶端）ID | 組態 → Microsoft App ID |
   | 用戶端密碼 | Microsoft App ID 旁的「管理密碼」→ 新增用戶端密碼 |
   | 目錄（租用戶）ID | 組態 → 應用程式租用戶識別碼 |

3. 用戶端密碼請複製「值」，不是「祕密識別碼」。「值」只會出現一次，離開 Azure 頁面前先貼到 AI Studio。
4. 點擊「儲存」。你會看到憑證驗證成功，Bot 變成啟用。

> 注意：用戶端密碼有到期日，過期後 Bot 就無法回覆。請記下到期日，到期前產生新密碼，由 Bot 建立者或 Agent 管理員到「連線設定」更新。

## 步驟 5：安裝到自己的 Teams <a href="#an-zhuang-app" id="an-zhuang-app"></a>

<figure><img src="../.gitbook/assets/bot-teams-upload-app.png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>上傳應用程式</td><td>在「管理您的應用程式」左上方</td></tr><tr><td>2</td><td>上傳自訂應用程式</td><td>選這個，再選 zip 檔</td></tr></tbody></table>

1. 在「連線設定」的「安裝 App」點擊「下載 App 套件」，憑證儲存後才能下載。你會得到一個 zip 檔，不用解壓縮。請留著，加入群組與團隊時還會用到。
2. 開啟 Teams，點擊左側的「應用程式」，再點擊「管理您的應用程式」。
3. 點擊「上傳應用程式」，選擇「上傳自訂應用程式」，再選剛才的 zip 檔。不要選「將應用程式提交給您的組織」，那是送交 IT 審核的流程。
4. 你會看到 App 的介紹視窗，點擊「新增」。
5. 看到「成功新增!」後，點擊「開啟」，私訊 Bot：

   ```text
   E-204 警報要怎麼處理？
   ```

   你會看到輸入中的提示，接著收到回答。

沒有「上傳自訂應用程式」時，代表組織關閉了這項功能，請洽 Teams 管理員。

## 步驟 6：加入群組與團隊 <a href="#jia-ru-qun-zu-yu-tuan-dui" id="jia-ru-qun-zu-yu-tuan-dui"></a>

自訂 App 在群組與團隊裡**搜尋不到**。要在每個群組或團隊的應用程式管理，再上傳一次同一個 zip 檔。

### 加入群組聊天

1. 開啟群組聊天，點擊右上角的成員圖示，選擇「新增代理程式」。
2. 點擊「管理您的應用程式」，再點擊「上傳應用程式」。
3. 選擇「上傳自訂應用程式」與同一個 zip 檔。
4. 點擊「新增」。
5. 在群組 @Bot 問一個問題，確認有回覆。

### 加入團隊

<figure><img src="../.gitbook/assets/bot-teams-select-channel.png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>選取頻道</td><td>選擇要使用 Bot 的頻道</td></tr><tr><td>2</td><td>開始</td><td>點擊後才算加入</td></tr></tbody></table>

1. 在團隊名稱旁開啟更多選項，選擇「管理團隊」，切換到「應用程式」。
2. 點擊「上傳應用程式」，選擇「上傳自訂應用程式」與同一個 zip 檔。
3. 點擊「新增」。你會看到「選擇要使用應用程式的位置。」
4. 選擇頻道，點擊「開始」。**點擊「開始」才算完成**；點到視窗外會直接關閉，App 不會加入。
5. 在頻道 @Bot 問一個問題，確認回答出現在同一則貼文底下。

連線完成了。回到案例頁繼續[步驟 4：技術員提問](tong-xun-bot.md#ti-wen)。

## Teams 的使用方式

* **群組與頻道要 @Bot** 才會回，私訊不用。
* **頻道裡沒有「思考中」提示。** 送出後請稍等，回答會出現在同一則貼文底下。私訊與群組會顯示輸入中。
* **頻道中每則貼文是一段對話。** 要接續前文，請在同一則貼文底下回覆並 @Bot。群組聊天則整個群組是一段對話。
* **頻道改名最多 7 天才會反映**在 AI Studio 的通知目的地，不影響通知送達。

## 問題排除

### 儲存憑證時三個欄位一起標紅

你會看到每個欄位都顯示「Microsoft 不接受這組憑證，請確認這個欄位。」Microsoft 不會指出是哪一個錯，所以三個欄位會一起標示。最常見的是用戶端密碼貼成「祕密識別碼」，請重新複製「值」。這次輸入的內容不會存進去，原本可用的憑證不受影響。

### Bot 沒有回覆 <a href="#mei-you-hui-fu" id="mei-you-hui-fu"></a>

* 確認 Azure Bot「組態」的「訊息端點」與 AI Studio 顯示的網址完全相同，而且點過「套用」。
* 確認 Azure Bot 的「頻道」中，Microsoft Teams 的狀態是 Healthy。
* 在群組或團隊沒有回覆時，確認 App 已加入該群組或團隊。加入團隊時要點擊「開始」。
* 其他原因請看[案例頁的問題排除](tong-xun-bot.md#wen-ti-pai-chu)。

### 在群組或團隊找不到 App

這是正常的，自訂 App 搜尋不到。請照[步驟 6](teams-bot.md#jia-ru-qun-zu-yu-tuan-dui)再上傳一次 zip 檔。

---
description: >-
  把 Agent 接到 Slack：建立 Bot、建立並安裝 Slack App、貼上憑證、邀請 Bot 進頻道。
---

# 接到 Slack

完成這一頁後，同事可以在 Slack 頻道 @Bot 提問，或直接私訊 Bot。完整案例請看[通訊平台 Bot：設備維修助手](tong-xun-bot.md)。

<figure><img src="../.gitbook/assets/bot-slack-thread-answer.png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="260">畫面內容</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td><code>@Equipment Assistant</code></td><td>在頻道 @Bot 提問</td></tr><tr><td>2</td><td><code>E-204: Sealing temperature too low</code></td><td>Bot 回在這則訊息的討論串裡，不會洗版頻道</td></tr></tbody></table>

## 事前準備

| 需要什麼 | 找誰 |
| --- | --- |
| 這個 Agent 的編輯權限 | Agent 管理員 |
| 在 Slack Workspace 建立與安裝 App 的權限 | Slack 管理員。公司若限制安裝 App，要先申請核准 |
| AI Studio 能從網際網路連到 | AI Studio 系統管理員 |

> 注意：同一個 Workspace 的人都能使用這個 Bot，並以你的權限取得回答。請先看[開始前要知道的事](tong-xun-bot.md#quan-xian-yu-zi-liao)。

## 步驟 1：在 AI Studio 建立 Bot

<figure><img src="../.gitbook/assets/bot-create-slack.png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>名稱</td><td>輸入 Bot 的名稱，也是 Slack App 名稱的預設值</td></tr><tr><td>2</td><td>平台</td><td>選擇 Slack</td></tr><tr><td>3</td><td>建立</td><td>建立 Bot，接著開啟「連線設定」視窗</td></tr></tbody></table>

1. 開啟 Agent，在功能選單點擊「整合」，選擇「Bot」分頁。
2. 點擊「建立」。你會看到「建立 Bot」視窗。
3. 輸入名稱，例如 `Equipment Assistant (Slack)`。這也是 Slack App 名稱的預設值，過長可能被截短。
4. 「平台」選擇 Slack，點擊「建立」。你會看到「連線設定」視窗，分成三步：「選擇 Workspace」、「建立並安裝」、「填入憑證」。

## 步驟 2：建立並安裝 Slack App

需要的設定 AI Studio 都已填好，不用自己設定權限與事件。

<figure><img src="../.gitbook/assets/bot-slack-create-button.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/bot-slack-new-app.png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>在 Slack 建立 App</td><td>開啟 Slack 的建立畫面</td></tr><tr><td>2</td><td>Workspace</td><td>選擇要安裝的工作空間</td></tr><tr><td>3</td><td>Next</td><td>前往下一步</td></tr></tbody></table>

1. 在「連線設定」點擊「在 Slack 建立 App」。你會看到 Slack 的建立畫面。
2. 在 Workspace 選擇要安裝的工作空間，點擊 Next。
3. 確認摘要，點擊 Create and Install。
4. 在授權頁點擊「允許」。App 就會裝進 Workspace。

「在 Slack 建立 App」無法自動帶入設定時，可以點擊「複製 Manifest」，到 Slack API 網站選擇 **Create New App → From a manifest**，貼上後建立 App。

## 步驟 3：貼上憑證

<figure><img src="../.gitbook/assets/bot-credentials-slack.png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>Bot User OAuth Token</td><td>Bot 的存取權杖</td></tr><tr><td>2</td><td>Signing Secret</td><td>用來確認訊息真的來自 Slack</td></tr><tr><td>3</td><td>儲存</td><td>驗證並儲存憑證，成功後 Bot 就會啟用</td></tr></tbody></table>

1. 回到 AI Studio 的「連線設定」，前往「填入憑證」。
2. 從 Slack App 的設定頁複製兩個值，貼到對應欄位：

   | 欄位 | 在 Slack App 設定頁的位置 |
   | --- | --- |
   | Bot User OAuth Token | OAuth & Permissions → Bot User OAuth Token，以 `xoxb-` 開頭 |
   | Signing Secret | Basic Information → App Credentials → Signing Secret |

3. 點擊「儲存」。你會看到「Bot 已啟用」，清單上的狀態變成綠色。

> 注意：這兩個值等同密碼，請不要貼到對話、文件或截圖中。儲存後 AI Studio 不會再顯示原文。

## 步驟 4：邀請 Bot 進頻道

1. 在要使用的頻道輸入下面的指令，把名稱換成你的 Bot：

   ```text
   /invite @Equipment Assistant
   ```

   這裡用的是 Slack 上看到的 App 名稱，示範是 `Equipment Assistant`；沒改過的話，會跟步驟 1 填的名稱一樣。

   你會看到 Bot 已加入頻道的訊息。

2. @Bot 問一個問題：

   ```text
   Line 3 出現 E-204，要怎麼處理？
   ```

   你會看到處理中的提示，接著 Bot 回在這則訊息的討論串。

3. 對 `line-support` 與 `production-alerts` 都做一次邀請。

連線完成了。回到案例頁繼續[步驟 4：技術員提問](tong-xun-bot.md#ti-wen)。

## Slack 的使用方式

* **每個討論串是一段對話。** 在同一個討論串追問，Bot 記得前文；在頻道另發一則訊息，就是新的對話。
* **頻道中要 @Bot 才會回**，在討論串追問時也請 @Bot。
* **私訊不用 @。** 整個私訊是同一段對話，換題目時請先送出[「重新開始」](tong-xun-bot.md#ti-wen)。

## 問題排除

### Bot 沒有回覆 <a href="#mei-you-hui-fu" id="mei-you-hui-fu"></a>

* 顯示「Bot 已啟用」但傳訊息沒有回，多半是 Signing Secret 貼錯。儲存時無法檢查這個值，請重新複製後再貼一次。
* 確認 Bot 已在頻道裡，沒有的話用 `/invite` 邀請。
* 其他原因請看[案例頁的問題排除](tong-xun-bot.md#wen-ti-pai-chu)。

### 儲存時顯示「Slack 不接受這個 Token，請重新複製後再貼上。」

確認貼的是 Bot User OAuth Token，而且 App 已經安裝到 Workspace。

### 私訊對象只顯示 ID <a href="#ming-cheng-xian-shi-id" id="ming-cheng-xian-shi-id"></a>

「編輯 Bot」會顯示「私訊對象的名字需要 users:read 權限，目前只顯示使用者 ID」。請照畫面上的步驟補權限：

1. 開啟 Slack API，選擇這個 App。
2. 在 OAuth & Permissions → Bot Token Scopes 加入 `users:read`。
3. 回到 Install App，重新安裝到 Workspace。
4. 重新開啟「編輯 Bot」。名字還沒出現時，再開一次。

重新安裝後 Token 不變，不用重貼憑證。缺少其他權限時，請參照[Bot - 補上 Slack 權限](bot.md#bu-shang-slack-quan-xian)。

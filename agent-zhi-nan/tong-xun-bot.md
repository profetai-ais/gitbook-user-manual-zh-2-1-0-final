---
description: >-
  用「設備維修助手」案例，把 Agent 接到 Slack、Microsoft Teams 或 LINE，讓同事直接提問，並在良率過低時自動通知。
---

# 通訊平台 Bot：設備維修助手

把做好的 Agent 變成 Slack、Microsoft Teams 或 LINE 上的 Bot，同事在平常用的通訊軟體裡就能提問，不需要 AI Studio 帳號。Agent 也能主動把排程結果或通知送到指定的頻道。

這一頁用「設備維修助手」從頭做一次。案例中的機台、文件與數字都是虛構的。

## 完成後的樣子

**技術員在頻道提問。** 包裝機跳出錯誤碼 `E-204`，技術員 @Bot 詢問，Bot 依設備 SOP 回覆處理步驟、備品料號與存放位置。

<figure><img src="../.gitbook/assets/bot-slack-thread-answer.png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="260">畫面內容</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td><code>@Equipment Assistant Line 3 shows E-204. What should I do?</code></td><td>技術員的提問：3 號線出現 E-204，該怎麼處理？</td></tr><tr><td>2</td><td><code>E-204: Sealing temperature too low</code></td><td>Bot 的回答：封口溫度過低，接著列出安全注意事項、處理步驟、預估時間與何時要往上通報</td></tr></tbody></table>

**良率過低時自動通知。** 排程每天早上檢查良率，低於 95% 才送訊息到產線的通知頻道，正常時不打擾。

<figure><img src="../.gitbook/assets/bot-slack-yield-alert.png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="260">畫面內容</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td><code>Production Alert — Line 3</code></td><td>3 號線的良率警示。<code>Yield: 93.2% (target 95%)</code> 表示良率 93.2%，低於目標 95%；接著列出主要不良是封口不牢（Weak seal），以及夜班出現 2 次 E-204 警報</td></tr></tbody></table>

## 開始前要知道的事 <a href="#quan-xian-yu-zi-liao" id="quan-xian-yu-zi-liao"></a>

* **Bot 以建立者的身分回答。** 不論誰提問，都套用 Bot 建立者的權限，Token 用量也算在建立者身上。
* **能傳訊息給 Bot 的人都用得到。** 請只接適合這些人看的資料，不要用能讀到機密資料的 Agent。
* **只處理文字。** Bot 不讀圖片與檔案。
* **AI Studio 要能從網際網路連到。** 平台會把訊息送到 AI Studio 的對外網址，不確定時請洽系統管理員。

需要的權限：

| 要做的事 | 需要的權限 |
| --- | --- |
| 建立、改名、啟用、停用、刪除 Bot，查看呼叫紀錄 | 這個 Agent 的編輯權限 |
| 更換憑證、修改通知目的地 | Bot 建立者或 Agent 管理員 |
| 在平台上建立 App 或官方帳號 | 依平台而定，請看各平台頁的「事前準備」 |

## 步驟 1：選平台 <a href="#xuan-ping-tai" id="xuan-ping-tai"></a>

|  | Slack | Microsoft Teams | LINE |
| --- | --- | --- | --- |
| 適合 | 辦公室同事 | 辦公室同事 | 現場人員 |
| 誰能使用 | 同一個 Workspace 的人 | 同一個組織（租用戶）的人 | **任何加好友的人** |
| 在頻道或群組提問 | 要 @Bot | 要 @Bot | 要 @Bot（@All 不會回） |
| 一段對話的範圍 | 私訊一段；頻道中每個討論串一段 | 私訊、群組聊天各一段；頻道中每則貼文一段 | 1 對 1 一段；整個群組共用一段 |
| 處理中的提示 | 有 | 私訊與群組有，頻道沒有 | 1 對 1 有（手機上看得到），群組沒有 |
| 回答格式 | 保留粗體、清單等格式 | 保留粗體、清單等格式 | 純文字 |
| 平台費用 | — | — | 較慢的回答與主動通知會扣每月訊息額度 |
| 需要誰協助 | 可能需要 Slack 管理員核准 App | 通常需要 IT 協助 Azure 與 Teams 權限 | 官方帳號的擁有者 |

同一個 Agent 可以接多個 Bot。選通知對象的選單只顯示 Bot 名稱，不顯示平台，所以接多個平台時，請在 Bot 名稱帶上平台名，例如：

```text
Equipment Assistant (Slack)
Equipment Assistant (Teams)
Equipment Assistant (LINE)
```

## 步驟 2：準備 Agent <a href="#zhun-bei-agent" id="zhun-bei-agent"></a>

已經有現成的 Agent 時，可以直接跳到[步驟 3](tong-xun-bot.md#jie-dao-ping-tai)。

1. 把下面兩段內容各存成一個檔案，檔名為 `equipment-sop.md` 與 `production-daily-report.md`。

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
5. 在 Agent 的[推論參數](liao-tian-agent.md#tui-lun-can-shu)切換到「指令」分頁，貼上這段指令後儲存：

   ```text
   你是設備維修助手，協助產線技術員處理機台警報。
   - 只依知識庫的內容回答。查不到時直接說查不到，不要猜測步驟、料號或數字。
   - 回答警報時，依序說明：意義、安全事項、處理步驟、需要的備品與位置、何時要往上通報。
   - 句子簡短，用編號列出步驟。
   ```

6. 在「調試預覽」輸入「Line 3 出現 E-204，要怎麼處理？」你會看到 Bot 之後會給的回答，請先確認內容正確。

> 注意：示範把良率放在文件裡，內容不會自動更新。實際使用時，請改接自己的資料來源，例如資料庫或報表工具。

## 步驟 3：接到平台 <a href="#jie-dao-ping-tai" id="jie-dao-ping-tai"></a>

選一個平台，照該頁做完再回來：

* [接到 Slack](slack-bot.md)
* [接到 Microsoft Teams](teams-bot.md)
* [接到 LINE](line-bot.md)

這個案例用到兩個頻道或群組，請先建好並把 Bot 加進去：

| 用途 | 示範名稱 |
| --- | --- |
| 技術員提問 | `line-support` |
| 接收良率通知 | `production-alerts` |

完成後，「整合」的「Bot」分頁會列出這個 Bot，狀態為綠色。

<figure><img src="../.gitbook/assets/bot-list-active.png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>Bot</td><td>「整合」裡的「Bot」分頁</td></tr><tr><td>2</td><td>建立</td><td>新增一個 Bot</td></tr><tr><td>3</td><td>啟用</td><td>綠色表示啟用中；尚未完成連線設定或已停用時不是綠色</td></tr><tr><td>4</td><td>平台</td><td>這個 Bot 接到哪個平台</td></tr><tr><td>5</td><td>最後活動</td><td>最近一次有人傳訊息給 Bot 的時間，Bot 送出的通知不算</td></tr></tbody></table>

## 步驟 4：技術員提問 <a href="#ti-wen" id="ti-wen"></a>

這一段可以直接轉給使用 Bot 的同事。

<figure><img src="../.gitbook/assets/bot-thread-reset.png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="260">畫面內容</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td><code>Which part do I need and where is it?</code></td><td>追問：需要哪個零件？放在哪裡？</td></tr><tr><td>2</td><td><code>Heater cartridge — part no. HC-178</code></td><td>加熱棒，料號 HC-178。Bot 記得前面談的是 E-204</td></tr><tr><td>3</td><td><code>!reset</code></td><td>清掉上下文，Bot 不會回覆這則訊息</td></tr><tr><td>4</td><td><code>I don't have any earlier messages from you in this conversation</code></td><td>Bot 表示這段對話沒有更早的訊息</td></tr></tbody></table>

1. 在 `line-support` 輸入 `@`，選擇 Bot，再輸入問題：

   ```text
   Line 3 出現 E-204，要怎麼處理？
   ```

   你會看到 Bot 回覆 E-204 的意義與處理步驟。通常要等數十秒。

2. 接著追問，一樣要 @Bot。Slack 與 Teams 頻道請在同一個討論串或貼文底下追問：

   ```text
   要換哪個零件？放在哪裡？
   ```

   你會看到 Bot 記得剛才談的是 E-204，回答加熱棒 `HC-178` 在 B 櫃第 2 層。

3. 要換題目時，先送出下列任一個指令，清掉前面的上下文：

   ```text
   重新開始
   ```

   `新對話`、`!reset`、`!new` 的效果相同。整則訊息只能有指令本身；在頻道或群組要先 @Bot。

   **Bot 不會回覆確認**，也不會留下呼叫紀錄。直接問下一題即可。

私訊 Bot（LINE 為 1 對 1 聊天）時不用 @，直接輸入問題。

## 步驟 5：每天自動檢查良率 <a href="#liang-lv-tong-zhi" id="liang-lv-tong-zhi"></a>

### 設定通知目的地 <a href="#tong-zhi-mu-di-di" id="tong-zhi-mu-di-di"></a>

Bot 只能把通知送到事先加入的「通知目的地」，每個 Bot 最多 20 個。

<figure><img src="../.gitbook/assets/bot-edit-destinations.png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>從 Slack 選擇頻道或私訊（可多選）</td><td>選擇要加入的頻道或私訊。Teams 與 LINE 顯示「選擇頻道或對話（可複選）」</td></tr><tr><td>2</td><td>加入所選頻道</td><td>把選好的頻道加到下方清單</td></tr><tr><td>3</td><td>目的地名稱</td><td>可以改成好認的名字，同一個 Bot 內不可重複</td></tr><tr><td>4</td><td>傳送測試訊息</td><td>紙飛機圖示，確認訊息送得到</td></tr><tr><td>5</td><td>最近推送</td><td>最近一次推送的結果與時間</td></tr></tbody></table>

1. 先讓對話出現在清單：在 `production-alerts` @Bot 問一個問題，或私訊 Bot 一次。Slack 頻道只要把 Bot 邀進頻道就會出現。
2. 在 Agent 功能選單點擊「整合」，選擇「Bot」分頁，將滑鼠移到這個 Bot 的列上，點擊右側的「編輯」。你會看到「編輯 Bot」視窗。
3. 在「通知目的地」的選單勾選 `production-alerts`，點擊「加入所選頻道」。
4. 點擊「儲存」。
5. 重新開啟「編輯 Bot」，在這個目的地右側點擊「傳送測試訊息」。你會看到頻道收到一則測試訊息，視窗顯示「最近推送：已送達（測試）」。

### 建立排程

<figure><img src="../.gitbook/assets/bot-schedule-instruction.png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>指令</td><td>寫明條件、要通知的內容，以及條件不成立時不要通知</td></tr><tr><td>2</td><td>通知目的地</td><td>用 <code>@</code> 選取的頻道，會變成標籤</td></tr></tbody></table>

1. 前往「工作 > 排程」，新增一個排程，Agent 選 `Equipment Assistant`，名稱填「良率警示」。各欄位的說明請參照[排程](../gong-zuo-zhi-nan/pai-cheng.md#cong-pai-cheng-guan-li-ye-mian-jian-li)。
2. 執行模式選「獨立模式」。
3. 在指令欄貼上：

   ```text
   查看生產日報中 Line 3 的良率。低於 95% 時，把產線、良率和主要不良原因通知 #production-alerts；否則不要通知任何人。
   ```

4. 刪掉指令中的 `#production-alerts`，在同一個位置輸入 `@`，從選單選擇 `production-alerts`。你會看到它變成標籤，這樣不會因為同名而送錯。
5. 週期選「自訂」，在「AI輔助生成」輸入「每天早上 8 點」。你會在「預覽」看到接下來的執行時間。
6. 設定執行上限，至少要啟用一項。
7. **不要**在「通知」的「Bot」選頻道。那裡選的頻道每次執行都會收到結果，不會看條件。
8. 儲存排程。

### 試跑一次

1. 在排程清單對「良率警示」點擊「執行」。Line 3 的良率是 93.2%，你會看到 `production-alerts` 收到警示。
2. 把指令中的 Line 3 改成 Line 1，儲存後再執行一次。Line 1 的良率是 97.1%，頻道不會收到訊息。
3. 試完把指令改回來。要檢查所有產線時，把「Line 3 的良率」改成「每條產線的良率」。

### 每次執行都要送結果

想每天固定收到日報摘要，不看條件，就另外建立一個排程：在「通知」的「Bot」點擊「+」，從「選擇通知目的地」選單選擇頻道。選單的格式是「Bot 名稱 › 目的地」。

```text
整理生產日報，每條產線一行，列出良率、產量與主要不良，並標出低於 95% 的產線。
```

兩種方式的差別：

|  | 指令中用 `@` 選頻道 | 「通知」的「Bot」選頻道 |
| --- | --- | --- |
| 何時送出 | Agent 判斷條件成立時 | 每次執行結束後 |
| 訊息內容 | Agent 撰寫的通知 | 排程名稱、執行時間與 Agent 的回答 |
| 適合 | 異常警示 | 日報、週報 |

## 步驟 6：把結論通知同事 <a href="#dui-hua-tong-zhi" id="dui-hua-tong-zhi"></a>

處理完問題後，可以在 AI Studio 的對話裡請 Agent 把結論送到頻道，不用切換到通訊軟體。

<figure><img src="../.gitbook/assets/bot-mention-picker.png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>頻道</td><td>已加入「通知目的地」的頻道，會列在 Bot 名稱底下</td></tr><tr><td>2</td><td>私訊</td><td>送給私訊過 Bot 的人</td></tr></tbody></table>

1. 在 Agent 的「調試預覽」輸入下面這段，最後輸入 `@`，從選單的「Bot · Bot 名稱」底下選擇 `line-support`：

   ```text
   把「Line 3 的 E-204 已排除，更換加熱棒 HC-178，試包 10 包正常」通知
   ```

2. 送出訊息。你會看到頻道收到一則通知。

Agent 發布後，在工作空間與它對話時也可以這樣做。通知送出後無法從 AI Studio 收回，請先確認內容與頻道。

在 Slack 與 Teams 上也可以直接請 Bot 通知，但只能送到同一個 Bot 的通知目的地。LINE 上的對話不支援。

## 步驟 7：確認有沒有送到 <a href="#que-ren-song-da" id="que-ren-song-da"></a>

### 排程日誌

開啟排程的「日誌」，看「通知」欄。執行成功不代表通知有送到，兩者要分開看。

<figure><img src="../.gitbook/assets/bot-schedule-log.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/bot-delivery-results.png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>通知</td><td>點擊可開啟「推送結果」</td></tr><tr><td>2</td><td>結果</td><td>這個目的地有沒有送到</td></tr><tr><td>3</td><td>原因</td><td>沒送到的原因，下方附錯誤碼</td></tr></tbody></table>

| 顯示 | 意思 |
| --- | --- |
| 已送達 | 所有目的地都收到 |
| 部分失敗 | 有些目的地沒收到，後面的數字是「已送達數／總數」 |
| 送達失敗 | 全部沒收到 |
| - | 這次沒有送通知，例如條件不成立 |

點擊「送達失敗」或「部分失敗」，會開啟「推送結果」，列出每個目的地的結果與原因。條件式排程顯示「-」時，點擊標題可以看 Agent 為什麼判斷不用通知。

排程推送失敗不會自動重送。排除原因後，請再執行一次排程。

### 呼叫紀錄

在「整合」的「Bot」分頁，將滑鼠移到 Bot 的列上，點擊「呼叫紀錄」，可以查 Bot 每次收發訊息的狀態、請求時間、對象與原因。

<figure><img src="../.gitbook/assets/bot-call-logs.png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>狀態</td><td>這次收發訊息的結果</td></tr><tr><td>2</td><td>請求時間</td><td>收到或送出訊息的時間</td></tr><tr><td>3</td><td>對象</td><td>頻道、群組或私訊的人</td></tr><tr><td>4</td><td>原因</td><td>失敗時顯示</td></tr></tbody></table>

| 類型 | 什麼時候出現 |
| --- | --- |
| 收到訊息 | 有人問 Bot |
| 排程推送 | 排程在「通知」的「Bot」選了頻道 |
| 依條件通知 | Agent 依指令或對話要求送出通知 |
| 測試訊息 | 點擊「傳送測試訊息」 |
| 連線檢查 | 系統檢查憑證是否有效 |

點擊「查看詳情」可看與平台往來的細節。

> 注意：呼叫紀錄只保留字數等資訊，不保存訊息內容。對話本身仍保存在 AI Studio，有權限的人可以從「檢視對話」查看，請告知使用 Bot 的同事。

## 換成你的情況

流程相同，只要換掉下面幾個地方：

| 情境 | 知識庫或資料來源 | 同事會問 | 通知條件 | 通知對象 |
| --- | --- | --- | --- | --- |
| 品保異常 | 檢驗規範、不良處理流程 | 這種外觀不良可以放行嗎？ | 不良率超過標準 | 品保頻道 |
| 庫存不足 | 料件清單、庫存資料 | 這個料號還有多少？ | 庫存低於安全存量 | 採購頻道 |
| IT 服務台 | 常見問題、申請流程 | VPN 連不上怎麼辦？ | 未結案件超過期限 | IT 值班頻道 |

條件請寫成可以量化的句子，並寫明不成立時不要通知。以庫存為例：

```text
查詢所有料件的庫存。低於安全存量時，把料號、目前庫存和安全存量通知採購頻道；都正常時不要通知任何人。
```

貼上後，把「採購頻道」換成用 `@` 選取的通知目的地。

## 停用與刪除 Bot <a href="#ting-yong" id="ting-yong"></a>

* **停用：** 在「編輯 Bot」關閉「啟用」，再點擊「儲存」。停用後 Bot 不回訊息，也不能送通知。
* **重新啟用：** 打開「啟用」並儲存，不用重填憑證，通知目的地也會保留。停用期間的訊息不會補答，請同事再問一次。
* **刪除：** 先到排程移除用到這個 Bot 的通知目的地，再刪除 Bot。平台上的 App 或官方帳號不會一起刪除，要另外到平台處理。

## 問題排除 <a href="#wen-ti-pai-chu" id="wen-ti-pai-chu"></a>

<details>

<summary>Bot 沒有回覆</summary>

依序確認：

1. 在頻道或群組提問時有沒有 @Bot。LINE 的 @All 不算。
2. 送出的是不是「重新開始」這類指令。Bot 不會回覆這些指令。
3. 「整合」的「Bot」分頁中，這個 Bot 是不是啟用中。
4. Bot 是不是還在這個頻道或群組裡。
5. 查看「呼叫紀錄」。有這筆紀錄時，看「原因」；沒有紀錄時，代表訊息沒有送到 AI Studio，請回平台頁檢查憑證與網址：[Slack](slack-bot.md#mei-you-hui-fu)、[Teams](teams-bot.md#mei-you-hui-fu)、[LINE](line-bot.md#mei-you-hui-fu)。

</details>

<details>

<summary>排程顯示「送達失敗」或「部分失敗」</summary>

點擊「通知」欄查看原因。常見的是「找不到頻道或對話，或 Bot 沒有權限存取，請確認目的地是否存在。」，通常是 Bot 被移出頻道。把 Bot 加回頻道後再執行一次排程，不用重設目的地。

原因是「這個目的地已從 Bot 移除，請重新選擇排程的通知目的地。」時，請編輯排程，重新選擇目的地。

</details>

<details>

<summary>Bot 回覆「目前使用量已達上限」</summary>

Bot 的用量算在建立者身上。建立者的額度用完時，所有人都會收到這則訊息。請建立者聯絡 AI Studio 管理員調整額度，恢復後請同事再問一次。

</details>

<details>

<summary>收到小鈴鐺通知「Bot 串接發生錯誤」，或原因顯示憑證已失效</summary>

平台上的憑證被撤銷、更換或過期時，Bot 建立者會收到系統通知。同類錯誤 24 小時內只通知一次。Bot 清單仍會顯示啟用，請以「呼叫紀錄」的原因為準。

請由 Bot 建立者或 Agent 管理員開啟「連線設定」，重新貼上憑證並儲存。

</details>

<details>

<summary>不能更換憑證或修改通知目的地</summary>

只有 Bot 建立者或 Agent 管理員可以修改。只有 Agent 編輯權限的人儲存時會被拒絕，請聯絡建立者或管理員處理。

</details>

<details>

<summary>通知目的地找不到要的頻道</summary>

對話要先出現過才選得到。請在該頻道或群組 @Bot 問一個問題，或私訊 Bot 一次，再重新開啟「編輯 Bot」。Slack 頻道要先把 Bot 邀進去。

</details>

<details>

<summary>名稱顯示成一串 ID，或還是舊名稱</summary>

* **Slack 私訊對象顯示 ID：** Slack App 缺少權限，處理方式請看[接到 Slack](slack-bot.md#ming-cheng-xian-shi-id)。
* **Slack 頻道顯示 ID：** 確認 Bot 還在頻道裡，且 Bot 是啟用中，再重新開啟「編輯 Bot」。
* **頻道改名後仍是舊名稱：** Slack 約一分鐘後重新開啟視窗即可；Teams 與 LINE 最多 7 天才會反映。偵測到改名時，會顯示「平台上的名稱已變更」，可選擇「改用新名稱」或「保留原名」。

名稱沒更新不影響收發訊息。

</details>

---
description: 錯誤追蹤統計一段時間內對話出錯的情形，協助管理員找出哪個 Agent 最常出錯、錯在哪裡，並請 AI 產生修改建議。
---

# 錯誤追蹤

錯誤追蹤會把一段時間內的執行紀錄整理成圖表，看得出出錯的比例、哪一天變多，以及哪個 Agent 最常出錯。例如使用者反映「這兩天常常回答到一半失敗」時，可以先從每日趨勢確認是哪一天開始變多，再找出是哪個 Agent、哪個工具出了問題。

{% hint style="info" %}
只有 AI Studio 管理員看得到這個頁面，詳見 [AI Studio 角色權限介紹](../ru-men-zhi-nan/ai-studio-jue-se-yu-quan-xian-shuo-ming.md)。
{% endhint %}

想逐則查看出錯的對話內容，請使用[對話監控](dui-hua-jian-kong.md)。

## 開啟錯誤追蹤頁面

<figure><img src="../.gitbook/assets/error-trace-overview.jpg" alt=""><figcaption></figcaption></figure>

在左側選單依序點擊 **分析**、**錯誤追蹤**，即可開啟頁面。

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>重新整理、篩選</td><td>重新載入資料，或依「來源」與「日期」篩選。日期預設為最近 7 天，一次最多查 31 天</td></tr><tr><td>2</td><td>用追蹤編號查詢</td><td>貼上追蹤編號，直接查看那一則回覆的執行過程，詳見下方「用追蹤編號查詢」</td></tr><tr><td>3</td><td>總筆數、出錯、出錯比例</td><td>符合目前條件的紀錄總數、其中出錯的筆數，以及出錯所占的比例</td></tr><tr><td>4</td><td>每日趨勢</td><td>每天正常與出錯的筆數。點擊某一天，整頁會只看那一天</td></tr><tr><td>5</td><td>各類出錯每日趨勢</td><td>每天各種錯誤的筆數，例如工具呼叫失敗、模型呼叫失敗。同一則問答有兩類出錯時，兩類各算一筆。點擊某一天，效果和每日趨勢相同</td></tr><tr><td>6</td><td>依來源統計</td><td>各個來源正常與出錯的筆數，例如工作空間、除錯預覽、排程、Agent API。來源的說明請參照<a href="dui-hua-jian-kong.md#dui-hua-lai-yuan">對話監控 - 對話來源</a></td></tr></tbody></table>

點擊圖表上的某一天後，頁面上方會出現對應的篩選標籤。移除標籤，就會回到原本的條件。

## 找出最常出錯的地方

<figure><img src="../.gitbook/assets/error-trace-ranking.jpg" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>出錯最多</td><td>依出錯筆數由多到少排列。點擊其中一項，右側會顯示它錯在哪裡，頁面上方也會出現可以移除的篩選標籤</td></tr><tr><td>2</td><td>產生修改建議</td><td>請 AI 分析出錯的 Agent，並建議怎麼修改，詳見下方「產生修改建議」</td></tr><tr><td>3</td><td>錯在哪裡</td><td>選取的項目出錯的位置，例如哪一個工具、技能、工作流程節點或模型。判斷不出位置時顯示「未知」。還沒選取時會顯示「點左側的項目，看它錯在哪裡。」</td></tr></tbody></table>

1. 在篩選中設定要查看的來源與日期。
2. 在「出錯最多」點擊要查看的項目。
3. 在「錯在哪裡」查看是哪個工具、技能、節點或模型出錯。
4. 到該 Agent 的設定頁修正，或點擊「產生修改建議」請 AI 協助分析。

> 注意：沒有開啟事件追蹤的 Agent 不會出現在「出錯最多」。

## 用追蹤編號查詢 <a href="#yong-zhui-zong-bian-hao-cha-xun" id="yong-zhui-zong-bian-hao-cha-xun"></a>

每一則回覆都有自己的追蹤編號。使用者回報問題時附上編號，管理員就能直接找到那一則回覆，不需要逐則翻找對話。

1. 請使用者在對話空間點擊 Agent 回覆下方的「複製追蹤編號」，把編號提供給你。
2. 在錯誤追蹤頁右上角的「用追蹤編號查詢」貼上編號後查詢。要一次查多則時，編號之間以空白、逗號或換行分隔。
3. 畫面會顯示這則回覆的追蹤鏈，看得出經過哪些服務、哪一段失敗。看法請參照[對話監控 - 查看執行時間軸與追蹤鏈](dui-hua-jian-kong.md#cha-kan-zhi-xing-shi-jian-zhou)。

> 注意：追蹤紀錄預設保存 30 天，超過後就查不到。

## 產生修改建議 <a href="#chan-sheng-xiu-gai-jian-yi" id="chan-sheng-xiu-gai-jian-yi"></a>

請 AI 分析 Agent 在這段期間的錯誤，並建議要改提示詞、工具、技能還是其他設定。每個 Agent 會各產生一份建議，完成後通知該 Agent 的建立者。

{% hint style="info" %}
這個功能依環境開放。「出錯最多」旁沒有「產生修改建議」按鈕時，表示目前的環境還沒有開放。
{% endhint %}

<figure><img src="../.gitbook/assets/error-trace-suggestion-dialog.jpg" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>時間區間</td><td>要分析的期間，沿用頁面上的日期篩選，最多 30 天</td></tr><tr><td>2</td><td>Agent 清單</td><td>這段期間出錯的 Agent，可以搜尋、全選或逐一勾選，一次最多 10 個</td></tr><tr><td>3</td><td>目前預覽</td><td>點擊清單中的 Agent，查看它能不能產生建議、出錯總筆數、可修的錯誤筆數與區間內最近執行。已經有建議時，可點擊「查看建議」</td></tr><tr><td>4</td><td>產生修改建議</td><td>送出勾選的 Agent，按鈕上的數字是目前勾選的數量</td></tr></tbody></table>

1. 在頁面的篩選中設定日期，區間不要超過 30 天。
2. 點擊「出錯最多」旁的 **產生修改建議**。
3. 勾選要分析的 Agent。
4. 點擊右下角的 **產生修改建議**。
5. 系統在背景產生，完成後會以系統通知告知 Agent 的建立者，點擊通知即可開啟建議。

> 注意：
>
> * 模型費用算在按下按鈕的人，不是 Agent 的建立者。
> * 超過 15 分鐘沒有完成時，會顯示「產生失敗」，可以重新產生。

### 不能勾選的 Agent

將滑鼠移到不能勾選的 Agent 上，可以看到原因：

| 原因                       | 說明                              |
| ------------------------ | ------------------------------- |
| 系統 Agent 不提供修改建議         | 系統內建的 Agent 無法修改                |
| 已有產生中的建議                 | 請等目前這份完成                        |
| 已有待處理的建議，處理或略過後才能再產生     | 請先開啟該份建議，交給 Agent Builder 修改或略過 |
| 你沒有這個 Agent 的修改權限，無法產生建議 | 請該 Agent 的建立者或有修改權限的人產生         |

Agent 旁顯示「無人可通知」時，表示建立者的帳號已停用，或已經沒有修改權限。這時仍可以產生建議，只是不會發通知。

### 哪些錯誤改設定就能修好

建議只針對「改設定修得好」的錯誤，其他錯誤只說明原因：

| 分類        | 錯誤                                                   |
| --------- | ---------------------------------------------------- |
| 可以改設定修好   | 工具呼叫失敗、回答未完成、工具呼叫達上限、Skill 載入失敗、知識庫處理失敗              |
| 要看錯誤內容才知道 | 模型呼叫失敗、Skill 執行失敗                                    |
| 只說明原因     | 模型限流、預算／額度不足、附件處理失敗、產物交付失敗、工作流程失敗、Skill 建置失敗、未分類執行失敗 |

各種錯誤的意思請參照[對話監控 - 異常事件](dui-hua-jian-kong.md#yi-chang-shi-jian)。

## 查看與處理修改建議 <a href="#cha-kan-yu-chu-li-xiu-gai-jian-yi" id="cha-kan-yu-chu-li-xiu-gai-jian-yi"></a>

<figure><img src="../.gitbook/assets/error-trace-suggestion-detail.jpg" alt=""><figcaption></figcaption></figure>

點擊系統通知，或在「產生修改建議」視窗的目前預覽點擊「查看建議」，即可開啟修改建議頁。

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>狀態</td><td>這份建議目前的處理狀態，詳見下方表格</td></tr><tr><td>2</td><td>摘要</td><td>這段期間主要出了什麼問題</td></tr><tr><td>3</td><td>建議修改</td><td>每一項會列出原因、建議、影響筆數，以及要修改的位置：提示詞、工具、技能、知識庫、模型設定或其他</td></tr><tr><td>4</td><td>略過</td><td>不處理這份建議。略過後無法復原，但可以重新產生新的建議</td></tr><tr><td>5</td><td>交給 Agent Builder 修改</td><td>開啟一段新的 Agent Builder 對話，並送出這份建議</td></tr></tbody></table>

往下還會列出「只解釋、不需改設定」與「看不到原因」的錯誤。這一頁只顯示診斷摘要，不含錯誤原文。

| 狀態          | 說明                                      |
| ----------- | --------------------------------------- |
| 產生中         | AI 正在分析                                 |
| 待處理         | 已產生完成，等待處理                              |
| 產生失敗        | 沒有產生成功，頁面會顯示原因，例如額度不足。可點擊「重新產生」，費用算在按的人 |
| 已交給 Builder | 已交給 Agent Builder 修改，可點擊「前往對話」查看        |
| 已略過         | 已選擇不處理，可以重新產生                           |

### 交給 Agent Builder 修改

1. 確認建議的內容。
2. 點擊 **交給 Agent Builder 修改**，系統會以你的身分開啟新的對話並送出建議。
3. 在對話中確認 Agent Builder 提出的修改，用法請參照 [Agent Builder](../agent-zhi-nan/agent-builder.md)。
4. 修改後實際提問一次，確認問題已經改善。

Agent Builder 不能使用時，按鈕會改為「前往設定頁」，請依建議自行修改。

### 誰看得到修改建議

* 只有 Agent 的建立者、產生這份建議的人與 AIS 管理員看得到。
* 要交給 Agent Builder 修改，必須有這個 Agent 的修改權限。

## 常見問題

<details>

<summary>用追蹤編號查不到紀錄</summary>

紀錄可能已超過保存天數（預設 30 天），或編號有誤。追蹤編號是 32 碼英數字（0–9、a–f），請確認有完整複製。

</details>

<details>

<summary>「產生修改建議」按鈕不能點</summary>

「出錯最多」還在載入、載入失敗，或這段期間沒有出錯的項目時，按鈕會停用。請先確認「出錯最多」有顯示資料，或調整日期後再試。

</details>

<details>

<summary>顯示「分析區間最多 30 天，請在頁面上縮短日期區間再產生。」</summary>

頁面最多可以查 31 天，但修改建議最多只分析 30 天。請把頁面的日期篩選縮短後，再開啟視窗。

</details>

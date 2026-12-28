---
description: 風險處置集中列出有風險的對話與被風險控管擋下的呼叫，讓管理員逐件判斷、停用 Agent 或金鑰，並結案。
---

# 風險處置

風險處置把有中、高風險的紀錄整理成案件，讓管理員知道該先看誰、先處理哪一件。例如某位使用者連續幾天試圖取得薪資資料，系統會把這些紀錄合成一件案件，管理員查看對話後可以停用他使用的金鑰，再結案。

{% hint style="info" %}
只有 **AI Studio 管理員**可以使用風險處置，詳見 [AI Studio 角色權限介紹](../ru-men-zhi-nan/ai-studio-jue-se-yu-quan-xian-shuo-ming.md)。
{% endhint %}

## 案件從哪裡來

| 來源   | 說明                                                                                                                                  |
| ---- | ----------------------------------------------------------------------------------------------------------------------------------- |
| 即時管控 | Agent 呼叫工具時，被[風險控管](../xi-tong-she-ding-zhi-nan/feng-xian-kong-guan.md)的規則擋下、送人工核准，或由 AI 判斷為中、高風險。「停止」規則算高風險，「人工核准」規則算中風險，核准放行的也會列入 |
| 對話掃描 | 對話結束後，由[對話風險審核](dui-hua-jian-kong.md#dui-hua-feng-xian-shen-he)評審為中、高風險                                                             |

同一位當事人的相關紀錄會合成一件案件：即時管控依「當事人＋規則」合併；對話掃描依「當事人＋類別」合併。

中風險的紀錄只列出「計分期間」內的，預設近 30 天，天數在[配置 - 計分與通知](../xi-tong-she-ding-zhi-nan/pei-zhi.md#feng-xian-fen-shu-gui-ze)設定；高風險不限天數，處理完才會離開清單。

## 開啟風險處置

在左側選單依序點擊 **分析**、**風險處置**。頁面分成「每日摘要」、「待處理」與「已處理」三個分頁，預設開啟「待處理」。

## 待處理 <a href="#dai-chu-li" id="dai-chu-li"></a>

### 當事人排行

<figure><img src="../.gitbook/assets/risk-handling-pending.jpg" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>分頁</td><td>切換每日摘要、待處理與已處理</td></tr><tr><td>2</td><td>搜尋</td><td>輸入當事人或追蹤編號</td></tr><tr><td>3</td><td>工具列</td><td>欄位設定、重新整理與篩選器。可依當事人、最久等待（滿 1、3、7 天）、來源篩選</td></tr><tr><td>4</td><td>排行</td><td>列出還有案件沒處理的當事人，點擊該列可查看他的案件</td></tr></tbody></table>

| 欄位    | 說明                                                                                                            |
| ----- | ------------------------------------------------------------------------------------------------------------- |
| 當事人   | 觸發風險的使用者。在例外名單中的人會有標籤                                                                                         |
| 風險分數  | 近 30 天的分數。達到門檻時顯示「達通知門檻」。計分方式在[配置 - 計分與通知](../xi-tong-she-ding-zhi-nan/pei-zhi.md#feng-xian-fen-shu-gui-ze)設定 |
| 高風險筆數 | 待處理案件中，高風險紀錄的筆數                                                                                               |
| 待處理件數 | 還沒結案的案件數                                                                                                      |
| 總筆數   | 待處理案件包含的紀錄總數                                                                                                  |
| 最久等待  | 等最久的案件已經放了多久                                                                                                  |

> 注意：
>
> * 風險分數只用於排序與提醒，不會限制使用。即時管控與對話掃描的紀錄都會直接計分，不必等案件結案；結案後再依判斷結果調整。
> * 同一人、同一天、同類風險只算最高的一次，所以總筆數多，分數不一定高。

### 案件清單

點擊排行中的一列，會列出這位當事人的所有待處理案件。

<figure><img src="../.gitbook/assets/risk-handling-cases.jpg" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>返回排行</td><td>回到當事人排行</td></tr><tr><td>2</td><td>篩選</td><td>可依等級、進來時間、分類、來源、筆數、已等待（天）、原因篩選</td></tr><tr><td>3</td><td>停用 Agent／金鑰</td><td>停用勾選案件用到的 Agent 或 API 金鑰，詳見下方「停用 Agent 或金鑰」</td></tr><tr><td>4</td><td>標為誤報</td><td>將勾選的案件標為誤報並結案</td></tr><tr><td>5</td><td>確認有問題</td><td>將勾選的案件標為確認有問題並結案</td></tr></tbody></table>

勾選案件後，項目 3～5 的按鈕才會出現。內容相近的案件可以一次處理；需要先看內容的，點擊該列開啟案件詳情。

### 查看案件並結案 <a href="#cha-kan-an-jian-bing-jie-an" id="cha-kan-an-jian-bing-jie-an"></a>

<figure><img src="../.gitbook/assets/risk-handling-detail.jpg" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>案件資訊</td><td>當事人、風險等級、分類等基本資料</td></tr><tr><td>2</td><td>執行時間軸</td><td>這次執行經過的步驟，看法詳見<a href="dui-hua-jian-kong.md#cha-kan-zhi-xing-shi-jian-zhou">對話監控 - 查看執行時間軸與追蹤鏈</a></td></tr><tr><td>3</td><td>審查依據</td><td>「理由」說明為什麼有風險；「原始訊息」是使用者當時的訊息；「管控規則」列出命中的規則、處理方式、被擋的呼叫與判斷紀錄，即時管控的案件才有內容</td></tr><tr><td>4</td><td>判斷結果</td><td>選擇「確認有問題」、「須注意」或「誤報」</td></tr><tr><td>5</td><td>原因</td><td>必填，最多 500 字。說明為什麼這樣判斷</td></tr><tr><td>6</td><td>結案</td><td>送出判斷，案件移到「已處理」</td></tr><tr><td>7</td><td>上一筆、下一筆</td><td>切換到前後的紀錄</td></tr></tbody></table>

1. 查看理由、原始訊息與執行時間軸，確認發生了什麼事。
2. 選擇判斷結果，並填寫原因。
3. 想避免同樣的事再發生時，勾選「建立管控規則」，結案後會接著開啟建立規則的視窗。該物件已經有人建立過規則時，會改為「編輯既有規則」。
4. 點擊 **結案**。

| 判斷結果  | 影響                                                            |
| ----- | ------------------------------------------------------------- |
| 確認有問題 | 分數改算 5 分，達到通知門檻時可能通知當事人                                       |
| 須注意   | 不調整分數，留下紀錄供之後留意                                               |
| 誤報    | 分數改算 0 分。規則造成的誤報會回頭檢查規則：AI 建立的規則誤報滿 2 次會自動停用，人建立的規則會通知物件管理員檢查 |

> 注意：
>
> * 結案後無法重新打開或改判，送出前請確認。
> * 「建立管控規則」只有在案件對得到特定的工具、知識庫、技能或 A2A Agent 時才會出現。

### 停用 Agent 或金鑰 <a href="#ting-yong-agent-huo-jin-yao" id="ting-yong-agent-huo-jin-yao"></a>

需要立刻阻止時，可以直接停用案件用到的 Agent 或 API 金鑰。

<figure><img src="../.gitbook/assets/risk-handling-disable.jpg" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>全選</td><td>選取所有可以停用的項目</td></tr><tr><td>2</td><td>清單</td><td>列出勾選案件用到的 Agent、Agent API 金鑰與個人 API 金鑰，以及擁有者、牽涉案件數與狀態。已經停用的項目無法勾選</td></tr><tr><td>3</td><td>停用</td><td>停用選取的項目，括號內為數量</td></tr></tbody></table>

> 注意：
>
> * 停用後其他人無法使用，擁有者可以在原本的設定頁重新啟用。
> * 停用不會結案，請另外完成判斷。
> * 當事人是 Agent 的建立者或開發者時，只停用 Agent 擋不住他，請一併停用相關的金鑰。
> * 系統層級的 Agent 只有系統管理員可以停用。

## 每日摘要 <a href="#mei-ri-zhai-yao" id="mei-ri-zhai-yao"></a>

每日摘要整理前一天新增的案件，以及還沒處理完的案件，適合每天上班時先看一次。摘要在每天 00:10 開始產生，通常 00:30 前完成。

<figure><img src="../.gitbook/assets/risk-handling-summary.jpg" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>通知設定</td><td>顯示每日通知是否開啟，並可設定收件人，詳見下方「設定每日通知」</td></tr><tr><td>2</td><td>數字卡</td><td>昨天新增的高風險與中風險件數、評審失敗與評審中的對話數，以及之前未處理的件數。點擊「到對話監控查看」，可直接列出評審失敗與評審中的對話</td></tr><tr><td>3</td><td>昨天新增、還沒處理</td><td>點擊「查看」開啟案件</td></tr><tr><td>4</td><td>之前未處理</td><td>更早以前還沒結案的案件，會標示已放幾天。點擊「到待處理」可查看全部</td></tr><tr><td>5</td><td>近 7 天每天新增案件</td><td>每天新增的高風險與中風險件數</td></tr><tr><td>6</td><td>7 天風險分數變化</td><td>近 7 天分數有變化的當事人，以及他近 30 天的分數</td></tr></tbody></table>

高風險超過 1 天、中風險超過 3 天沒有處理時，會標示「放太久」。

### 設定每日通知

<figure><img src="../.gitbook/assets/risk-handling-notify.jpg" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>寄送每日摘要通知</td><td>開啟或關閉每日通知</td></tr><tr><td>2</td><td>收件人</td><td>開啟通知時至少選一位，只能選啟用中的 AI Studio 管理員</td></tr><tr><td>3</td><td>儲存</td><td>套用設定</td></tr></tbody></table>

摘要產生後，收件人會收到站內通知與 Email。收件人後來不再是管理員，或沒有設定 Email 時，會標示「不會收到」。

## 已處理 <a href="#yi-chu-li" id="yi-chu-li"></a>

列出近 30 天結案的案件，方便回頭查看當時怎麼判斷。

<figure><img src="../.gitbook/assets/risk-handling-done.jpg" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>工具列</td><td>欄位設定、重新整理與篩選器</td></tr><tr><td>2</td><td>搜尋</td><td>輸入當事人或追蹤編號</td></tr><tr><td>3</td><td>已處理清單</td><td>顯示結論、處理人、處理時間與原因，點擊該列可查看結案紀錄</td></tr></tbody></table>

## 常見問題

<details>

<summary>「待處理」一直沒有案件</summary>

沒有中、高風險的紀錄時，清單會是空的。如果預期應該要有，請到 **系統設定 → 配置 → Agent → 風險控管** 確認：

1. 「對話掃描」分頁的「啟用對話掃描」是否開啟。送審方式選「只在管理員手動送審時檢查」時，要先到[對話監控](dui-hua-jian-kong.md#dui-hua-feng-xian-shen-he)送審。
2. 「即時管控」分頁的「規則檢查」或「AI 判斷」是否開啟。只開規則檢查時，還要有啟用中的規則。
3. 當事人是否在[例外名單](../xi-tong-she-ding-zhi-nan/pei-zhi.md#li-wai-ming-dan)中。例外期間不會被即時攔截，對話掃描的紀錄也不會進入待處理。

</details>

<details>

<summary>不小心結案了，可以改嗎</summary>

無法重新打開或改判。可以在「已處理」查看當時的結論與原因。

</details>

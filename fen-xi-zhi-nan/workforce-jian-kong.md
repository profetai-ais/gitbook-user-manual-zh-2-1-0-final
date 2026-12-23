# Workforce 監控

Workforce 監控用於集中查看 Assistant 與 Workforce 的容量使用情況及工作狀態，協助管理者掌握目前可用名額、正在執行與排隊中的工作，並透過趨勢資料辨識高負載時段。

> 此功能顯示的是當下的執行容量與工作狀態，不代表一段時間內累積的 Token 使用量。

## Assistant 與 Workforce 的差異

<figure><img src="../.gitbook/assets/image (772).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (771).png" alt=""><figcaption></figcaption></figure>

系統會依 Agent 的設定，自動判斷執行時使用 Assistant 或 Workforce 名額。判斷只看 Agent 本身的設定，與使用者是誰、從哪個畫面或透過 API 呼叫無關。Agent 只要符合下表任一項 Workforce 條件，即會使用 Workforce 名額；若皆不符合，則使用 Assistant 名額。兩種類型各有獨立的名額上限，彼此不共用。

{% hint style="info" %}
Agent 的設定變更後，系統會立即重新判斷其所屬類型。
{% endhint %}

> 註 : AI Studio Copilot 因使用 SubAgent，因此會計入 Workforce。

### Agent 設定項目

在 Agent 設定頁面中，開啟或綁定下表 Workforce 欄打勾的任一項功能，該 Agent 即會使用 Workforce 名額。

<figure><img src="../.gitbook/assets/image.png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th>設定項目</th><th align="center">Assistant</th><th align="center">Workforce</th><th>說明</th></tr></thead><tbody><tr><td>知識庫</td><td align="center">✔</td><td align="center"></td><td>綁定幾個都不影響。</td></tr><tr><td>記憶</td><td align="center"></td><td align="center">✔</td><td>開啟「記憶參考」或「自動記憶最佳化」任一項即算，詳見<a href="../agent-zhi-nan/ji-yi.md">記憶</a>。</td></tr><tr><td>工具</td><td align="center">✔</td><td align="center"></td><td>包含內建工具、MCP 工具及 AutoML，綁定幾個都不影響。</td></tr><tr><td>技能</td><td align="center">✔</td><td align="center"></td><td>綁定幾個都不影響。</td></tr><tr><td>SubAgents</td><td align="center"></td><td align="center">✔</td><td>需綁定至少一個 Agent。</td></tr><tr><td>A2A</td><td align="center"></td><td align="center">✔</td><td>在「協作」的「A2A」分頁加入至少一個外部 Agent，詳見<a href="../neng-li-zhi-nan/a2a.md#rang-agent-zai-dui-hua-zhong-shi-yong">A2A - 讓 Agent 在對話中使用</a>。</td></tr></tbody></table>

使用者在[個人化](../ge-ren-she-ding/agent-memory.md)中的記憶設定屬於個人設定，不影響 Agent 的名額類型。

### 排程

建立排程不會改變 Agent 的名額類型。排程執行時使用 Assistant 或 Workforce 名額，依排程所綁定 Agent 的設定而定。排程的建立方式詳見 [排程](../gong-zuo-zhi-nan/pai-cheng.md)。

## 查看目前容量

頁面上方分別顯示 Assistant 與 Workforce 的容量卡片，讓管理者比較兩種類型目前的負載情況。

![Workforce 監控－Assistant 與 Workforce 容量卡片](../.gitbook/assets/workforce-monitor-capacity.png)

| 欄位       | 說明                               |
| -------- | -------------------------------- |
| **使用率**  | 目前執行中名額占 `Limit` 的比例，用於快速判斷整體負載。 |
| **執行中**  | 目前正在執行，且已占用名額的工作數量。              |
| **排隊中**  | 因目前沒有可用名額，正在等待執行的工作數量。           |
| **名額上限** | 依客戶 License 決定的最大同時執行名額。         |
| **剩餘名額** | 依當下使用情況，目前仍可啟動工作的執行名額。           |

* 授權不限名額時，「名額上限」顯示「不限」，「剩餘名額」顯示「∞」。

當剩餘名額為 0 時，代表目前名額皆在使用中。支援排隊的工作會先進入 `Queued`，待前方工作結束並釋出名額後，再自動開始執行；排隊屬於正常的等待狀態，並不代表執行失敗。

## 查看使用趨勢

使用率與執行數趨勢顯示指定時間範圍內的容量變化：

![Workforce 監控－使用率與執行數趨勢](../.gitbook/assets/workforce-monitor-trend.png)

* **柱狀圖執行數趨勢**：呈現各時間點正在執行的工作數量。
* **折線圖使用率**：呈現名額使用率的變化。

可調整時間範圍觀察使用高峰，判斷 Assistant 或 Workforce 是否經常接近容量上限，並作為後續名額配置與使用調整的參考。

## 追蹤執行活動

頁面下方的「活動」區域同時列出 Assistant 與 Workforce 的工作，分成「執行中」與「排隊中」兩塊，標題旁會顯示目前的數量，例如「3 個執行中」「2 個排隊中」。頁面每 10 秒會自動更新一次。

### 執行中

<figure><img src="../.gitbook/assets/image (104).png" alt=""><figcaption></figcaption></figure>

正在執行的工作以卡片顯示，最近開始的排在前面。一頁顯示 5 張，超過時可用下方的左右按鈕翻頁。

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>已執行時間</td><td>這筆工作取得名額到現在經過的時間，例如「2 分 15 秒」，會持續往上計時</td></tr><tr><td>2</td><td>中止執行</td><td>停止這筆工作並歸還名額，詳見下方「中止執行與移至隊首」</td></tr><tr><td>3</td><td>執行通道</td><td>以圖示區分這筆工作使用 Assistant 或 Workforce 名額，將滑鼠移到圖示上會顯示通道名稱</td></tr><tr><td>4</td><td>Agent 名稱</td><td>執行這筆工作的 Agent。將滑鼠移上去會顯示完整名稱與執行識別碼</td></tr><tr><td>5</td><td>問題摘要</td><td>對話的標題與使用者輸入的摘要。系統管理員在 <strong>系統設定 → 配置 → 系統設定</strong> 開啟「併發槽卡片內容」後才會顯示</td></tr><tr><td>6</td><td>來源與開始時間</td><td>這筆工作從哪個管道發起，例如聊天、WebApp、Agent API、排程或工作流程，以及開始執行的時間</td></tr></tbody></table>

### 排隊中

<figure><img src="../.gitbook/assets/image (105).png" alt=""><figcaption></figcaption></figure>

排隊中的工作以表格列出，依執行通道與佇列順位排列。

<table data-search="false"><thead><tr><th>欄位</th><th>說明</th></tr></thead><tbody><tr><td>佇列順位</td><td>這筆工作在佇列中的順位，1 代表下一個取得名額</td></tr><tr><td>執行通道</td><td>使用 Assistant 或 Workforce 名額</td></tr><tr><td>名稱</td><td>執行這筆工作的 Agent</td></tr><tr><td>問題摘要</td><td>對話的標題。只有開啟「併發槽卡片內容」、而且有資料時才會出現這一欄</td></tr><tr><td>來源</td><td>這筆工作從哪個管道發起，例如聊天、WebApp、Agent API、排程或工作流程</td></tr><tr><td>使用者</td><td>送出這筆工作的使用者</td></tr><tr><td>入隊時間</td><td>開始排隊的時間</td></tr><tr><td>執行節點 ID</td><td>系統採多節點部署、而且排隊的工作分散在不同節點時才會出現</td></tr></tbody></table>

* 可以在搜尋欄輸入 Agent 名稱、使用者或執行通道搜尋，也可以用篩選器依欄位篩選。
* 點擊重新整理可立即更新清單。

> 若系統採多節點部署，佇列順位代表工作在所屬節點內的順位，不是全系統的唯一名次，因此清單中可能出現相同的佇列順位。

### 中止執行與移至隊首

管理者可以手動處理卡住或需要優先處理的工作：

| 操作   | 位置                                | 說明                                                                                                          |
| ---- | --------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| 中止執行 | 執行中卡片的右上角；排隊中表格將滑鼠移到列上時，出現在列尾     | 確認視窗會詢問「中止這筆執行？」，點擊「中止」後送出。執行中的工作不會立即中斷，進行中的模型呼叫會在下一個步驟停止並歸還名額；排隊中的工作會直接移出佇列，不會執行。中止的工作無法從中斷的地方接續，使用者需要重新送出 |
| 移至隊首 | 排隊中表格將滑鼠移到列上時，出現在列尾；佇列順位為 1 時不會出現 | 確認後，這筆工作會排到所屬佇列的最前面，其他工作的順位會跟著往後移                                                                           |

## 注意事項

* Assistant 與 Workforce 的名額相互獨立；其中一種類型已滿，不代表另一種類型也沒有可用名額。
* 排隊工作取得名額後會自動開始執行，通常不需要手動重新送出。
* 即時語音對話不占用 Assistant 或 Workforce 名額，因此不會列入此頁面的使用數據。
* 此頁面用於掌握整體容量；個別對話中的排隊提示，仍以該對話畫面顯示的即時狀態為準。

## 常見問題

<details>

<summary>為 Agent 開啟記憶後，為什麼開始需要排隊？</summary>

開啟「記憶參考」或「自動記憶最佳化」後，Agent 會立即改用 Workforce 名額。Workforce 與 Assistant 的名額各自獨立，且 Workforce 的名額上限通常較少，因此在使用量較高時較容易進入排隊。綁定 SubAgents，或在「協作」的「A2A」分頁加入外部 Agent，也是相同情況，詳見 [Assistant 與 Workforce 的差異](workforce-jian-kong.md#assistant-yu-workforce-de-cha-yi)。

</details>

<details>

<summary>綁定 MCP 工具或建立排程，會讓 Agent 改用 Workforce 名額嗎？</summary>

不會。工具（包含 MCP 工具與 AutoML）、知識庫、技能與排程皆不影響名額類型，只有開啟記憶、綁定 SubAgents，或在「協作」的「A2A」分頁加入外部 Agent，會讓 Agent 改用 Workforce 名額。

</details>

<details>

<summary>AI Studio Copilot 顯示排隊中，是功能異常嗎？</summary>

不是。AI Studio Copilot 使用 SubAgent，屬於 Workforce，顯示排隊中代表目前 Workforce 名額已滿，並非 Copilot 故障。待其他工作結束並釋出名額後，Copilot 會自動開始執行，不需要重新送出。

</details>

---
description: >-
  A2A（Agent-to-Agent）讓 AI Studio 的 Agent 與其他平台的 Agent 互相呼叫。本頁說明如何登錄外部 Agent，並讓
  Agent 在對話中把問題委派給它們。
---

# A2A

## A2A 是什麼

A2A（Agent-to-Agent）是讓不同平台的 AI Agent 互相呼叫的公開標準。每個支援 A2A 的 Agent 都有一張 **Agent Card**（名片），寫著它的名稱、能做哪些事，以及要怎麼驗證。只要知道對方的網址與名片，不論對方是用 Dify、LangGraph、n8n 或 AI Studio 建立的，都能互相發問。

AI Studio 的 A2A 分為兩個方向：

| 方向          | 說明                                                                                        | 設定位置                                                                |
| ----------- | ----------------------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| 呼叫外部 Agent  | 讓 AI Studio 的 Agent 在對話中把問題轉給外部 Agent，再把答案整理給使用者。例如採購 Agent 遇到「某供應商的交期」時，轉問供應商提供的查詢 Agent | 能力 → A2A（本頁）                                                        |
| 公開自己的 Agent | 把 AI Studio 的 Agent 開放給外部系統呼叫。例如把「設備異常診斷」Agent 開放給合作廠的系統，對方帶著金鑰就能直接發問                     | Agent 設定頁 → 整合 → A2A，詳見[整合 - A2A](../agent-zhi-nan/zheng-he.md#a2a) |

{% hint style="info" %}
使用 A2A 前，系統管理員需先在「系統設定 → 配置 → 能力」設定 A2A 允許連線的主機與對外網址，詳見[配置 - A2A 對外網址與允許連線的主機](../xi-tong-she-ding-zhi-nan/pei-zhi.md#a2a-dui-wai-wang-zhi-yu-yun-xu-lian-xian-de-zhu-ji)。操作時若看到「系統尚未設定對外網址」或「不在 A2A 允許連線的主機清單內」的提示，多半是這裡尚未設定。
{% endhint %}

## 進入 A2A 頁面

<figure><img src="../.gitbook/assets/A01-navigation.png" alt=""><figcaption></figcaption></figure>

點擊左側選單「能力」，再點擊「A2A」，即可登錄與管理外部 Agent。

## 頁面介紹

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>新增</td><td>新增一筆外部 Agent</td></tr><tr><td>2</td><td>搜尋</td><td>依名稱搜尋</td></tr><tr><td>3</td><td>工具列</td><td>由左到右為調整顯示欄位、重新整理、篩選，以及只看特定建立者的項目</td></tr><tr><td>4</td><td>啟用</td><td>綠點代表啟用中。停用的外部 Agent 不會出現在 Agent 可委派的清單中</td></tr><tr><td>5</td><td>上線／離線</td><td>系統定期檢查連線的結果。離線通常是對方服務沒有啟動、網址錯誤，或主機不在允許連線的清單中</td></tr><tr><td>6</td><td>⋮ 更多</td><td>設定 A2A 頁面本身的權限，只有管理員看得到，詳見下方「權限」</td></tr></tbody></table>

清單會顯示每筆外部 Agent 的啟用狀態、名稱、建立者、版本、端點與修改日期。

## 新增外部 Agent

<figure><img src="../.gitbook/assets/A03-create-external-agent.png" alt=""><figcaption></figcaption></figure>

1. 點擊右上角「新增」。
2. 填寫名稱、端點與 Agent Card 路徑（請向對方索取）。
3. 依對方要求選擇驗證方式，需要時填入金鑰。
4. 點擊「建立」。回到清單後，看到「上線」就代表連線成功。

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">欄位</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>名稱</td><td>在 AI Studio 裡顯示的名稱，點擊右側地球按鈕可設定多國語言名稱</td></tr><tr><td>2</td><td>端點</td><td>對方 A2A 服務的網址，由對方提供</td></tr><tr><td>3</td><td>Agent Card 路徑</td><td>對方名片的位置，常見為 <code>/.well-known/agent-card.json</code>。也可以貼上名片的完整網址，但必須和端點在同一個網站（開頭的 http／https、主機與 port 都相同），否則會出現「Agent Card 網址必須和 endpoint 在同一個網站…」。AI Studio 會讀取名片，了解對方能做哪些事</td></tr><tr><td>4</td><td>對話模式</td><td>多輪對話時由誰負責記住上下文，選項說明見下表</td></tr><tr><td>5</td><td>版本</td><td>一般維持「自動」，系統會依對方名片宣告的協定版本連線。若對方名片寫 1.0 但實際只支援 0.3，會出現連得上卻問不到答案的情況，這時把版本改成 0.3 即可</td></tr><tr><td>6</td><td>驗證方式</td><td>依對方要求選擇，選項說明見下表。對方沒有要求驗證時，選擇「不需要驗證」</td></tr><tr><td>7</td><td>使用說明</td><td>寫給同事看的備註，例如什麼情況適合使用它</td></tr><tr><td>8</td><td>建立</td><td>儲存後系統會立即試連一次，清單上會顯示上線或離線</td></tr></tbody></table>

### 對話模式

| 選項               | 說明                                                                            |
| ---------------- | ----------------------------------------------------------------------------- |
| 由 AIS 指派 Context | 由 AI Studio 在第一輪對話建立 Context ID，之後的對話沿用同一個 ID。不確定時使用此預設選項                     |
| 由伺服器指派 Context   | 由遠端伺服器在第一輪對話建立 Context，之後的對話沿用其回傳的 Context ID。對方要求自行管理上下文時（例如 LangGraph）選擇此選項 |

切換對話模式後，會關閉現有的 Context，並在下一輪開始新的對話。

### 驗證方式

選擇需要金鑰的驗證方式後，下方會出現金鑰欄位。金鑰儲存後不會再顯示原文，要更換時請重新輸入。

<figure><img src="../.gitbook/assets/a2a-authentication-options.png" alt=""><figcaption></figcaption></figure>

| 驗證方式    | AI Studio 實際送出            | 要填什麼                                      |
| ------- | ------------------------- | ----------------------------------------- |
| API Key | `x-api-key` 標頭            | 在「API 金鑰」填入對方提供的金鑰（必填）                    |
| Bearer  | `Authorization: Bearer …` | 在「Token」填入 Token 本身（必填）                   |
| Basic   | `Authorization: Basic …`  | 分別填入「使用者名稱」與「密碼」。兩格都留空代表不帶憑證；只填一格時，另一格也要填 |
| 不需要驗證   | 不帶任何憑證                    | 不用填                                       |

## 日常管理

將滑鼠移到清單任一列，右側會出現操作按鈕：

<figure><img src="../.gitbook/assets/v210-a2a-row-actions.jpg" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>使用中的 Agent</td><td>查看有哪些 Agent 在「協作」中加入了這個外部 Agent，詳見下方「查看使用中的 Agent」</td></tr><tr><td>2</td><td>重新連線</td><td>立即再試連一次，更新上線／離線狀態</td></tr><tr><td>3</td><td>Agent Card</td><td>查看對方名片的內容，包含能做哪些事、範例提問與連線資訊，詳見下方「查看 Agent Card」</td></tr><tr><td>4</td><td>⋮ 更多</td><td>收合「編輯」與「刪除」。「編輯」可修改設定，或關閉「啟用」；刪除後，Agent 就不能再委派給它</td></tr><tr><td>5</td><td>名稱</td><td>點擊名稱可進入詳情頁，管理這筆外部 Agent 的權限</td></tr></tbody></table>

看得到哪些按鈕，依你對這筆外部 Agent 的權限而定：「使用中的 Agent」需要編輯或刪除權限，「重新連線」與「編輯」需要編輯權限，「刪除」需要刪除權限，「Agent Card」每個人都看得到。

### 查看 Agent Card

<figure><img src="../.gitbook/assets/A06-agent-card.png" alt=""><figcaption></figcaption></figure>

點擊該列的「Agent Card」，右側會開啟 Agent Card 視窗，分成兩個分頁：

* **摘要**：用白話整理名片內容，包含對方的名稱與描述、「連線資訊」（驗證方式與端點），以及「它能做什麼」。點擊每一項技能可展開查看「可以這樣問」的範例提問。Agent 會依這些內容判斷要不要找它幫忙。
* **原始 JSON**：名片的完整內容，點擊右上角的複製按鈕可複製整份 JSON。

名片寫了驗證方式、但端點是 `http://` 開頭時，摘要會提醒「端點是 http://，驗證資料可能以未加密方式傳送。」。

名片由 AI Studio 代為讀取，會帶上這筆外部 Agent 設定的驗證方式。讀不到時，視窗會顯示「無法讀取 Agent Card，遠端可能暫時連不上、憑證有誤，或回傳的不是有效 JSON。請稍後重試，或確認連線設定。」，並附上名片網址與「重試」按鈕，詳見下方常見問題。

### 暫停使用

<figure><img src="../.gitbook/assets/A07-active-toggle.png" alt=""><figcaption></figcaption></figure>

暫時不想讓 Agent 使用某個外部 Agent 時，在編輯視窗關閉「啟用」即可，不需要刪除。

### 查看使用中的 Agent

將滑鼠移到清單任一列，點擊「使用中的 Agent」按鈕，可查看目前有哪些 Agent 在「協作」中加入了這個外部 Agent。視窗會列出每個 Agent 的發布狀態、名稱、建立者與使用的 A2A。

![A2A 清單的使用中 Agent 按鈕](../.gitbook/assets/21-a2a-agent-in-use-button.png)

![A2A 使用中的 Agent 視窗](../.gitbook/assets/21-a2a-agent-in-use-dialog.png)

外部 Agent 正被 Agent 使用時，停用（單筆或批次）或刪除（單筆或批次）前，系統會先列出「受影響的 Agent」，並提醒這個動作可能影響這些 Agent 的回應或相關任務的執行，確認後才會繼續。啟用時不會檢查。沒有 Agent 使用時，停用會直接完成；刪除則顯示一般的刪除確認。刪除後，系統會自動把它從這些 Agent 的「協作」中移除，並通知這些 Agent 的擁有者。

> 注意：「使用中的 Agent」按鈕只有對這筆外部 Agent 有編輯或刪除權限時才會顯示。

### 批次操作

<figure><img src="../.gitbook/assets/A08-batch-operations.png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>勾選</td><td>可一次選取多筆，表頭的勾選框為全選</td></tr><tr><td>2</td><td>批次啟用／停用</td><td>一次切換所選項目的啟用狀態</td></tr><tr><td>3</td><td>批次刪除</td><td>刪除前會再確認一次</td></tr><tr><td>4</td><td>已選擇 N 項</td><td>點擊 × 可取消全部勾選</td></tr></tbody></table>

## 權限

每一筆外部 Agent 都有自己的權限名單。使用者必須在名單內，才能在對話中使用它。

<figure><img src="../.gitbook/assets/A09-detail-tabs.jpg" alt=""><figcaption></figcaption></figure>

在清單中點擊名稱會進入詳情頁：

* **一般**：與編輯視窗相同的設定，修改後點擊右下角「儲存」。有未儲存的修改時按返回，會先詢問是否儲存，詳見[AI Studio 介面基礎介紹 - 離開前確認未儲存的變更](../ru-men-zhi-nan/ji-chu-jie-mian-jie-shao.md#li-kai-qian-que-ren-wei-chu-cun-de-bian-geng)。
* **權限**：決定哪些同事可以看到、使用或修改這筆外部 Agent。建立者會自動成為「Agent 管理員」，並標示為擁有者。

點擊「新增」可加入組織、公司、部門、角色或個人，並選擇權限：

| 權限        | 可以做的事       |
| --------- | ----------- |
| Agent 管理員 | 修改、刪除，並管理成員 |
| Agent 編輯者 | 修改設定        |
| Agent 使用者 | 在對話中使用      |

此外，A2A 頁面本身也有權限，決定誰能進入 A2A 頁面、能不能新增，由管理員在清單右上角「⋮」設定。頁面權限與單筆外部 Agent 的權限分開設定。

## 讓 Agent 在對話中使用

1. 進入要委派問題的 Agent 設定頁，在「協作」中加入外部 Agent。只能加入在「能力 → A2A」登錄、且你有使用權限的外部 Agent。
2. 對話時，Agent 會依外部 Agent 名片上的描述與技能範例，判斷要不要把問題轉給它。
3. 不需要在指令中寫死對方的名稱。想引導 Agent 時，可在指令中寫「遇到供應商交期問題，請詢問外部的供應商查詢 Agent」這類描述。

> 在「協作」中加入哪些外部 Agent，Agent 就只會委派給哪些。若 Agent 挑錯對象，請先檢查對方名片的描述與技能範例是否寫得清楚。

「協作」的其他操作方式，請參照[聊天 Agent - Agent 協作](../agent-zhi-nan/liao-tian-agent.md#agent-xie-zuo)。

### 對方處理比較久時

外部 Agent 一時還沒處理完時，Agent 會先告訴你對方還在處理，不需要重新發問。系統會在背景每 30 秒查詢一次，查到結果後，原本的對話會自動多一輪，由 Agent 接續回答你原本的問題。當時沒有開著這段對話的話，會在你下次打開這段對話時接續。

* 外部 Agent 已被刪除或你已沒有使用權限，或連續約 5 分鐘都查詢失敗（例如對方連不上）時，系統同樣會自動多一輪，由 Agent 告訴你取不到結果。
* 自動接續只適用於工作空間與調試預覽的對話。多人對話，以及透過 Web App、Agent API 等整合方式進行的對話不會自動接續，需要再問一次才會取回結果。

### 查看 Agent 之間的對話

Agent 把問題委派給外部 Agent 時，可以查看雙方實際說了什麼，確認 Agent 問了什麼、對方怎麼回答。

<figure><img src="../.gitbook/assets/a2a-agents-conversation.png" alt=""><figcaption></figcaption></figure>

1. 在對話中點擊該則回覆上方的執行狀態，右側會開啟「執行詳情」。
2. 切換到「Agent 間的對話」分頁。

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>執行狀態</td><td>點擊後開啟「執行詳情」</td></tr><tr><td>2</td><td>Agent 間的對話</td><td>只有委派給外部 Agent 的回覆才會出現這個分頁</td></tr><tr><td>3</td><td>我方 Agent</td><td>送給外部 Agent 的問題，顯示 Agent 名稱</td></tr><tr><td>4</td><td>外部 Agent</td><td>對方的回覆，顯示名稱、「External」標籤與回覆時間。內容較長時會先收起，可展開查看全文</td></tr></tbody></table>

* 對方回覆失敗時會以警示樣式標示；沒有收到回覆時會顯示「沒有收到對方回覆」與錯誤摘要。
* 同一則回覆委派多次時，會依時間列出每一輪。

> 注意：Agent 需在「對話面板 → 對話顯示」開啟「執行過程」，回覆上方才會顯示執行狀態，詳見[聊天 Agent - 執行過程](../agent-zhi-nan/liao-tian-agent.md#zhi-xing-guo-cheng)。透過 WebApp 開啟的對話不會顯示這個分頁。

## 常見問題

<details>

<summary>新增外部 Agent 時出現「主機 ○○ 不在 A2A 允許連線的主機清單內」</summary>

完整訊息為「主機 ○○ 不在 A2A 允許連線的主機清單內，請到『系統設定 → 能力 → A2A 允許連線的主機』加入 ○○。」，○○ 是對方的主機，代表它不在允許連線的清單中。請管理員到「系統設定 → 配置」，在「A2A 允許連線的主機」加入對方的主機，例如 `partner.example.com` 或 `partner.example.com:8443`，儲存後立即生效。

</details>

<details>

<summary>清單一直顯示「離線」</summary>

先點擊該列的「重新連線」。仍然離線時，請依序檢查：端點網址是否正確、對方服務是否啟動、主機是否在允許連線的清單中、驗證方式與金鑰是否正確。

</details>

<details>

<summary>點擊 Agent Card 時顯示「無法讀取 Agent Card」</summary>

名片由 AI Studio 代為讀取，會帶上這筆外部 Agent 設定的驗證方式。對方服務暫時連不上、驗證方式或金鑰有誤，或回傳的不是有效的 JSON 時，都會出現這個訊息。請先點擊視窗中的「重試」；仍然失敗時，請檢查這筆外部 Agent 的端點、Agent Card 路徑、驗證方式與金鑰是否正確，也可以點擊視窗中的名片網址，直接在瀏覽器開啟確認。

</details>

<details>

<summary>新增或修改時出現「這個 A2A endpoint 已經被登錄過了。」</summary>

表單上方會顯示「這個 A2A endpoint 已經被登錄過了。」，並提示「此位址已被登錄（可能是別人登錄而你看不到），請登錄者分享給你。」。同一個端點在整個系統中只能登錄一次，可能是其他人已經登錄但沒有分享給你。請登錄的人把你加入那一筆的權限名單。

</details>

<details>

<summary>9/3 以前建立的外部 Agent，編輯時「驗證方式」是空白的</summary>

9/3 驗證方式改版以前建立的外部 Agent，使用的是舊的驗證方式（以 `X-A2A-API-Key` 標頭送出金鑰）。這種方式只有舊版的 AI Studio 認得，「驗證方式」選單已經沒有這個選項，所以打開編輯時會顯示空白。原本的設定與金鑰都還在，不會因此失效。

* **連線與委派都正常時**：可以不用處理。只修改其他欄位並點擊「儲存」，驗證方式與金鑰會照舊保留。
* **清單顯示「離線」，或委派時對方回覆驗證失敗時**：通常是對方已經改版或不是 AI Studio，不認得舊的驗證方式。請在「驗證方式」依對方要求重新選擇（對方是 AI Studio 公開的 Agent 時，選擇「API Key」），重新填入金鑰後點擊「儲存」，再點擊該列的「重新連線」確認狀態。

> 注意：改選驗證方式後，原本的金鑰不會沿用，一定要重新填寫。

</details>

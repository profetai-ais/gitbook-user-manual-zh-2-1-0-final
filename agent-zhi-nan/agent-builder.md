---
description: ProfetAI Agent Builder 讓你用對話建立、修改 Agent。每次修改都會留下版本，可以查看變更紀錄並回到先前的版本。
---

# Agent Builder

## Agent Builder 是什麼

ProfetAI Agent Builder 是 AI Studio 內建的 Agent，可以用描述需求的方式建立聊天 Agent 或工作流程 Agent，也可以查詢、修改既有 Agent 的設定。

例如告訴它「建一個客服 Agent，回答產品問題，要查產品 FAQ 知識庫」，它會先擬好名稱、描述、指令與開場白，需要你決定的事（例如有兩個名稱相近的知識庫）再用選項卡問你，最後列出確認卡，你按下「建立」才會建立。

* 任何設定變更前都會先出確認卡，按下卡上的按鈕才會套用。
* 每次修改都會記錄成一個版本，可以查看變更紀錄並回到某一版。
* Agent Builder 不提供刪除 Agent，要刪除請到 Agent 清單操作，詳見[管理 Agent](guan-li-agent.md)。

{% hint style="info" %}
只有管理員與領域使用者可以使用 ProfetAI Agent Builder。Agent Builder 使用的模型由系統管理員設定（「Agent Builder 模型」）。
{% endhint %}

## 開始和 Agent Builder 對話

<figure><img src="../.gitbook/assets/c1-add-with-agent-2.jpg" alt=""><figcaption></figcaption></figure>

有兩種方式可以使用 Agent Builder：

| 方式                                 | 說明                                                                                                                                                |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| Agent 清單的「新增 → 透過 Agent」           | 系統會把 ProfetAI Agent Builder 加入工作空間，並帶你進入和它的對話                                                                                                     |
| 在對話中輸入「@」選擇 ProfetAI Agent Builder | 在工作空間任一 Agent 的對話，或 Agent 設定頁的調試預覽中呼叫。Agent Builder 會在背景執行，你可以繼續和原本的 Agent 對話，詳見下方「[在其他對話中使用](agent-builder.md#zai-qi-ta-dui-hua-zhong-shi-yong)」 |

1. 到 Agent 清單，點擊右上角 **新增**。
2. 選擇 **透過 Agent**。
3. 在對話中描述要建立的 Agent，或要修改哪一個 Agent。

> 注意：看不到「透過 Agent」時，代表你沒有 Agent Builder 的使用權限，請洽管理員確認你的帳號角色。

## 用對話建立 Agent

<figure><img src="../.gitbook/assets/c2-create-card.jpg" alt=""><figcaption></figcaption></figure>

1. 描述 Agent 的用途、要查的資料、要用的工具或技能。
2. Agent Builder 會先擬好推得出來的設定，例如名稱、描述、指令、開場白與起始問題；需要你決定的事會用選項卡問你。
3. 出現建立確認卡後，確認每一項設定。
4. 點擊 **建立**。

確認卡上的標示：

| 標示       | 說明                                                                |
| -------- | ----------------------------------------------------------------- |
| 建議       | Agent Builder 依你的描述擬的值                                            |
| 維持系統預設   | 你沒有提到的選填項目，套用和在 Agent 清單手動建立時相同的預設值。這些項目會收成一列「維持系統預設（N 項）」，點開可以查看 |
| 系統預設對話模型 | 沒有指定模型時，使用系統預設的對話模型                                               |

* 建立的 Agent 是「未發布」狀態，擁有者是你。回覆中的連結可以開啟這個 Agent 的設定頁。
* 描述與標籤是必填的。沒有合適的標籤時，Agent Builder 會問你要不要建立新的標籤，你同意後才會建立；沒有建立標籤的權限時，無法建立 Agent，請洽管理員。
* 要建立工作流程 Agent 時，Agent Builder 會在背景請 Workflow Builder 畫出工作流程，確認卡會列出工作流程的節點清單。工作流程直接存在這個 Agent 底下，不會另存成模板。
* Agent 需要的技能還不存在時，Agent Builder 會在背景請 Skill Builder 建立，技能存好後自動加進 Agent。

### 修改確認卡的內容

確認卡還沒按下按鈕前，直接在對話中打字說要改什麼（例如「名稱改成 XX」「再加一個知識庫」），Agent Builder 會照改並出一張新的確認卡，舊的卡會失效。可以一直修改，直到按下「建立」或「取消」為止。

> 注意：輸入「好」「就這樣」這類文字不會建立 Agent，請按卡上的「建立」。輸入和這個 Agent 無關的問題時，Agent Builder 會照常回答，確認卡不受影響。

## 修改既有的 Agent

對你有編輯權限的 Agent，可以請 Agent Builder 查詢設定、修改設定，或移除掛載的知識庫、工具、技能等。

<figure><img src="../.gitbook/assets/c3-modify-card.jpg" alt=""><figcaption></figcaption></figure>

1. 說明要改哪一個 Agent、改什麼。
2. 修改確認卡會列出每一項的「改前」與「改後」。
3. 點擊 **套用**。

| 卡片內容   | 說明                                                                                                                                         |
| ------ | ------------------------------------------------------------------------------------------------------------------------------------------ |
| 使用中提醒  | Agent 正在使用中時，卡片會顯示「這個 Agent 正在使用中，修改會影響使用的人。」並列出原因，例如「已發布」「已分享給其他人」「最近有其他人使用」「被其他 Agent 當成 SubAgent」「被協作專案引用」「被工作流程引用」；查不到時顯示「無法確認是否有人在使用」 |
| 紅色確認卡  | 移除掛載、回到先前的版本、分享與成員權限、金鑰、A2A 公開等動作，會用紅色外框的確認卡，確認鈕會寫出動作，例如「移除」「回到這一版」                                                                        |
| 設定已被變更 | 出卡之後有人在設定頁改了同一項設定時，按下確認不會執行，卡片會顯示「設定已被變更」，Agent 的設定維持不變                                                                                    |

* 移除掛載只會把資源從 Agent 移除，資源本身不會被刪除，卡片會註明「只移除掛載，資源本身不會被刪除。」
* 對你只有使用權限的 Agent，Agent Builder 只能列出它的名稱，無法讀取或修改設定。

## 變更紀錄與回到先前的版本

請 Agent Builder 列出某個 Agent 的變更紀錄，對話中會出現「變更紀錄」卡，列出每一版的版本號（例如「第 3 版」）、摘要、時間與操作人。

<figure><img src="../.gitbook/assets/c4-change-log.jpg" alt=""><figcaption></figcaption></figure>

1. 在變更紀錄卡上，點擊要回到的那一版右側的 **回到這一版**。
2. 出現紅色確認卡後，確認內容，點擊 **回到這一版**。

* 回到某一版會存成一個新的版本，不會刪除中間的紀錄。工作流程 Agent 的工作流程也會一併還原。
* 有無法還原的項目時，確認卡會列出來。

## 金鑰只顯示一次

請 Agent Builder 建立 API 金鑰這類祕密資料時，對話中會出現金鑰卡，一開始只顯示遮罩後的值。點擊 **顯示金鑰** 才會顯示完整內容，可以複製。

* 金鑰只會顯示一次，重新整理頁面後只剩遮罩值。
* 已經顯示過時，卡片會說明無法再次顯示；需要時請重新產生。

## 另存成工作流程模板

可以請 Agent Builder 把某個工作流程 Agent 的工作流程另存成模板。模板會出現在[工作流程模板](../mu-ban-zhi-nan/gong-zuo-liu-cheng-mu-ban-guan-li.md)清單，擁有者是你；原本 Agent 的工作流程不會改變。

## 在其他對話中使用 <a href="#zai-qi-ta-dui-hua-zhong-shi-yong" id="zai-qi-ta-dui-hua-zhong-shi-yong"></a>

在工作空間的對話，或 Agent 設定頁的調試預覽中輸入「@」，選擇 **ProfetAI Agent Builder** 或 **ProfetAI Skill Builder**，Builder 會在背景執行，你可以繼續和原本的 Agent 對話。

<figure><img src="../.gitbook/assets/c5-builder-workbar.jpg" alt=""><figcaption></figcaption></figure>

輸入框上方會出現「Builder 背景任務」工作列，列出這段對話的背景任務，點擊工作列可以展開或收合。

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>狀態圖示</td><td>轉圈代表進行中；手掌代表等你處理（例如等你回答、確認或儲存草稿）；虛線圓圈代表等待中（例如排隊中、等其他 Builder）；勾代表完成；叉代表失敗或逾時。將滑鼠移到圖示上可以看到詳細狀態</td></tr><tr><td>2</td><td>Builder 名稱與任務說明</td><td>執行這個任務的 Builder，以及任務在做什麼</td></tr><tr><td>3</td><td>查看</td><td>任務在等你回答、確認或儲存草稿時才會出現，點擊會捲到對話中對應的卡片。等你回答時，按鈕名稱為「去回答」</td></tr><tr><td>4</td><td>取消</td><td>取消這個任務。可以取消的任務才會顯示</td></tr></tbody></table>

* Builder 需要你回答或確認時，原本的 Agent 會在對話中轉問；Builder 的確認卡與草稿卡也會出現在這段對話，並標示來源，例如「來源：Skill Builder」。
* 任務完成後，原本的 Agent 會回覆結果。
* 每個人同時最多 3 個任務在進行，超過的會排隊；等你回答的任務不佔名額。
* 等你回答超過 24 小時，任務會逾時。
* 在對話中按停止，會同時取消這段對話所有的背景任務；刪除對話也會取消。
* Agent Builder 問了 3 輪仍缺必要資訊時，會一次列出缺少的項目，工作列顯示「需要補充」。24 小時內直接在對話中回覆，就能接著做。
* 同一段對話同時有 Agent Builder 與 Skill Builder 的任務時，原本的 Agent 會判斷兩者是否相關；你沒有說技能要給誰用時，會先問「這個技能要給誰用」。
* 多人對話、Agent Connect 與 Claw Agent 的對話不能呼叫 Builder。

## 常見問題

<details>

<summary>看不到「透過 Agent」，或 @ 選單中沒有 ProfetAI Agent Builder</summary>

代表你沒有 Agent Builder 的使用權限，請洽管理員確認你的帳號角色。多人對話、Agent Connect 與 Claw Agent 的對話也不會列出 Builder。

</details>

<details>

<summary>輸入「好」之後為什麼沒有建立 Agent？</summary>

文字不能當作確認，請按確認卡上的「建立」或「套用」。在卡片還沒作答前打的字，會被當成要修改卡片的內容。

</details>

<details>

<summary>確認卡顯示「設定已被變更」</summary>

出卡之後，有人在 Agent 設定頁改了同一項設定。請 Agent Builder 重新讀取這個 Agent 目前的設定，再提出一次修改。

</details>

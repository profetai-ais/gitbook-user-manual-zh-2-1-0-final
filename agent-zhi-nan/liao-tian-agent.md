---
description: 聊天 Agent 可讓使用者直接與大型語言模型互動，適用於腦力激盪、資訊摘要、產生格式化文字內容等任務，且無須擔憂敏感資料外洩。
---

# 聊天 Agent

## **基本設定**

<figure><img src="../.gitbook/assets/image (666).png" alt=""><figcaption></figcaption></figure>

聊天 Agent 首頁主要分為幾個部分，如下所示：

1. **Agent 功能選項**：功能選項區包含以下連結，每個連結都會開啟對應的設定頁面
2. **基本資訊**：可察看 Agent 名稱、建立和編輯時間與人員和啟用狀態
3. **應用設置：** 根據 Agent 類型提供 Agent 行為的相關設定
4. **調試預覽：** 讓使用者測試問答結果是否如預期

### 設定數量標示

<figure><img src="../.gitbook/assets/image (50).png" alt=""><figcaption></figcaption></figure>

應用設置中，「知識」「工具」「技能」「記憶」等設定列的齒輪右上角會以數字標示已設定的數量，不需要點開設定視窗就能確認。

* **記憶**：開啟「記憶參考」時顯示 1，關閉時不顯示數字。「自動記憶最佳化」與記憶萃取指引不列入計算，即使開啟自動記憶最佳化，只要記憶參考是關閉的就不會顯示數字。
* 數字依已儲存的設定顯示：在設定視窗中切換後按「取消」，數字不會改變；按「儲存」後會立即更新。

## **推理參數**

設定包括兩個分頁：「**參數**」和「**指令**」。

### **參數**

使用者能透過調整「**參數**」分頁中的項目，以控制 Agent 的回覆行為。

<figure><img src="../.gitbook/assets/image (670).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (669).png" alt=""><figcaption></figcaption></figure>

推理參數用於設定 Agent 使用的模型，以及模型產生回覆時的生成方式、回覆長度與上下文範圍。

開啟推理參數的設定視窗後，可在「參數」分頁中調整相關設定。系統會依所選模型是否支援思考參數，自動顯示不同欄位。

#### 選擇模型

在「模型」欄位中選擇 Agent 使用的模型。模型名稱旁的標籤會顯示其支援能力，例如「對話」、「語音」或「即時互動」。

選擇模型後，下方會顯示：

| 資訊         | 說明                     |
| ---------- | ---------------------- |
| 輸入         | 每 100 萬個輸入 Token 的參考費用 |
| 輸出         | 每 100 萬個輸出 Token 的參考費用 |
| 最大 Token 數 | 該模型支援的 Token 上限        |

可使用的模型、功能標籤及費用資訊，會依系統管理員的設定而有所不同。各模型適合的使用情境可參考 [ModelHub - 各功能的模型建議](../xi-tong-she-ding-zhi-nan/mo-xing.md#ge-gong-neng-de-mo-xing-jian-yi)。

#### 欄位顯示方式

系統會依模型是否支援思考參數，顯示對應欄位：

| 模型類型    | 顯示欄位                           |
| ------- | ------------------------------ |
| 不支援思考參數 | 溫度、Top P、最大 Token 數、上下文視窗、視窗大小 |
| 支援思考參數  | 思考程度、最大 Token 數、上下文視窗、視窗大小     |

切換模型後，系統會自動更新可設定的欄位，不需要手動切換設定模式。

#### 一般模型的參數設定

當模型不支援思考參數時，可設定以下生成參數。

#### 溫度

控制回答的穩定程度與變化程度。

* 可設定範圍：`0–2`，預設為 `0.5`
* 越接近 `0`：回答較穩定、集中，適合需要一致性或準確性的任務。
* 數值越高：回答較多元、有變化，適合創意發想或開放式內容。超過 `1` 以後回答可能變得發散，建議先小幅調整並用調試預覽測試。

可拖曳滑桿，或直接在右側輸入數值。

#### Top P

控制模型產生回答時可選用內容的範圍。

* 可設定範圍：`0–1`
* 數值較低：回答較集中、保守。
* 數值較高：回答的用詞與內容變化較多。

若沒有特定的模型調校需求，建議保留系統預設值。

#### 支援思考參數的模型

當模型支援思考參數時，畫面會顯示「思考程度」，並隱藏「溫度」與「Top P」。

#### 思考程度

設定模型處理問題時使用的思考程度。較高的思考程度適合複雜分析或多步驟任務，但通常也可能需要較長的回覆時間及較多 Token。

<table data-header-hidden data-search="false"><thead><tr><th></th><th></th></tr></thead><tbody><tr><td>設定值</td><td>適用情境</td></tr><tr><td>無</td><td>不額外指定思考程度，適合直接、簡單的問答</td></tr><tr><td>低</td><td>簡單判斷、摘要或格式轉換等任務</td></tr><tr><td>中</td><td>一般分析、內容整理及多數日常任務</td></tr><tr><td>高</td><td>複雜指令、深入分析或多步驟任務</td></tr><tr><td>極高</td><td>需要更完整推導與較深入判斷的任務</td></tr><tr><td>最高</td><td>使用模型可提供的最高思考程度，適合高度複雜的任務</td></tr></tbody></table>

實際可選的思考程度會依模型及系統設定而異。若系統管理員未替模型啟用某個等級，該選項不會出現在選單中。

> 注意：上表只是常見的例子。選單中實際的選項、名稱，以及預先選取的等級，都由系統管理員在「ModelHub」中各模型的「思考程度」設定，詳見 [ModelHub - 思考程度](../xi-tong-she-ding-zhi-nan/mo-xing.md#si-kao-cheng-du)。

#### 共用參數

以下欄位會顯示於兩種類型的模型。

#### 最大 Token 數

設定模型單次回覆可產生的最大 Token 數。

* 可拖曳滑桿或直接輸入數值。
* 可設定的上限會依所選模型而不同。
* 模型支援的上限會顯示在「模型」欄位下方。
* 數值越大，模型可產生的回覆越長，但也可能增加處理時間與 Token 用量。

此設定代表允許使用的最大值，不表示每次回覆都會使用完整額度。

#### 上下文視窗

控制模型產生回答時，是否參考近期的歷史對話。

| 設定值 | 說明                |
| --- | ----------------- |
| 開啟  | 模型會參考指定範圍內的近期對話   |
| 關閉  | 模型不會使用此設定帶入歷史對話內容 |

開啟後，畫面會顯示「視窗大小」欄位。

#### 視窗大小

設定模型可參考的近期對話範圍。

* 可設定範圍：`1–50`
* 數值越大，模型可參考的近期對話越多。
* 較大的視窗有助於維持長對話的上下文，但也可能增加 Token 用量。
* 此欄位只有在開啟「上下文視窗」時才會生效。

完成設定後，點擊「儲存」套用變更。若切換了模型，建議再次確認各項參數，因為不同模型支援的欄位及數值上限可能不同。

> 注意：若選擇的是思考型模型，模型會額外產生推理 Token，實際費用可能較一般模型高；思考程度（Reasoning Effort）越高，Token 用量通常也越多。

### 指令

使用者可以使用「指令」分頁來定義提示，以控制 Agent 的語言、角色、語氣等。

<figure><img src="../.gitbook/assets/image (671).png" alt=""><figcaption></figcaption></figure>

#### **使用範本新增提示詞**

使用者能從模板快速添加所需的應用模板。

<figure><img src="../.gitbook/assets/image (672).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (673).png" alt=""><figcaption></figcaption></figure>

1. 直接從空白處新增；或是在有提示詞的情況下，使用滑鼠選取要新增的位置。
2. 點擊「模板」按鈕打開模板清單，選擇想要添加的模板類型。
3. 產生對應的模板，新增的模板會以反選的方式產生，可再根據自身的需求編輯模板。
4. 點擊「儲存」按鈕，完成編輯。

#### **用 AI 產生或改寫指令** <a href="#shu-ru-xu-qiu-chan-sheng-ti-shi-ci" id="shu-ru-xu-qiu-chan-sheng-ti-shi-ci"></a>

指令編輯器可以請 AI 從空白產生指令、改寫整份指令，或只改寫選取的一段。依你是否在下方輸入框填寫需求、是否先選取文字，AI 會做不同的事：

| 怎麼操作                      | AI 會做什麼                                   |
| ------------------------- | ----------------------------------------- |
| 輸入框留空，直接點擊 ✨              | 指令是空的時，依這個 Agent 目前的設定產生指令；已有指令時，一鍵優化整份指令 |
| 在下方輸入框描述需求，再按 Enter 或點擊 ✨ | 依描述產生或改寫**整份**指令                          |
| 在編輯器選取一段文字，點擊浮出的「✨ 改寫」    | 只改寫選取的部分。可以描述想怎麼改，也可以不填直接送出，AI 會潤飾這一段     |

<figure><img src="../.gitbook/assets/image (674).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (675).png" alt=""><figcaption></figcaption></figure>

**產生或改寫整份指令**

1. 在編輯器下方的輸入框輸入對指令的需求；想直接優化目前的指令時可以留空。
2. 按下鍵盤上的 Enter 鍵或點擊右邊的 ✨ 按鈕，等待 AI 完成。
3. 確認結果，可再依需求編輯。
4. 點擊「儲存」按鈕，完成編輯。

**只改寫選取的內容**

<figure><img src="../.gitbook/assets/v210-rewrite-1.jpg" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/v210-rewrite-2.jpg" alt=""><figcaption></figcaption></figure>

1. 在編輯器中用滑鼠選取要改寫的文字，旁邊會浮出「✨ 改寫」。
2. 點擊「✨ 改寫」，在輸入框描述想怎麼改寫（提示文字為「請描述想怎麼改寫選取的內容...」），也可以不填。
3. 送出後，AI 只會替換選取的部分，其他內容不變。
4. 確認結果後點擊「儲存」。

* AI 處理中，編輯器會顯示處理中的畫面，無法儲存；完成後如果不滿意，可以點擊「撤銷」回到改寫前的內容。
* 改寫失敗或逾時時，指令不會被變更，畫面會提示「改寫失敗或逾時，內容未變更，請再試一次」。
* 選取的內容太長時，會提示「內容太長，請圈選部分內容再改寫」，請選取較短的段落。
* 送出後又修改了選取的那一段時，會提示「內容已變更，請重新選取要改寫的文字。」。
* AI 改寫後若遺失了技能或工具的引用，指令不會被變更，畫面會提示「AI 改寫時遺失了引用，內容未變更，請再試一次」。
* 只有檢視權限的人看不到 AI 輸入框。
* 工作流程的 LLM 節點也是同樣的操作方式。不同的是，LLM 節點的提示詞與輸入框都是空的時，✨ 按鈕無法點擊，會提示「請先輸入內容，或在輸入框描述要寫什麼」。

> 注意：生成或改寫指令時，系統會參考此 Agent 目前的設定（例如已加入的工具、技能與協作的 Agent），讓產生的指令與 Agent 實際可用的能力一致。此時畫面右下角會顯示通知，提示本次會參考這些設定。改寫後的指令不會保留技能與工具的引用，請重新用「/」選取，詳見[在指令中引用技能與工具](liao-tian-agent.md#zai-zhi-ling-zhong-yin-yong-ji-neng-yu-gong-ju)。

#### **在指令中使用系統變數**

指令中可以加入系統變數，讓 Agent 在對話時取得目前使用者與對話的資訊，例如依使用者的帳號或名稱調整回覆。在指令輸入框中輸入「/」會開啟選單，從「系統」群組選擇變數，加入後會以灰色標籤顯示。同一個選單也可以引用技能與工具，詳見下方說明。

| 變數                     | 說明                                                                                                       |
| ---------------------- | -------------------------------------------------------------------------------------------------------- |
| `system.sessionId`     | 目前對話的 ID                                                                                                 |
| `system.userId`        | 目前登入使用者在 AI Studio 的使用者 ID                                                                               |
| `system.account`       | 目前登入使用者在 AI Studio 的帳號                                                                                   |
| `system.userName`      | 目前登入使用者在 AI Studio 的名稱                                                                                   |
| `system.userEmail`     | 目前登入使用者在 AI Studio 的 Email                                                                               |
| `system.loginProvider` | 使用者這次的登入方式：`local`（AI Studio 帳號）、`ad`、`entra_id`、`google`、`github`                                       |
| `system.userToken`     | 使用者登入 AI Studio 的 token，屬於登入憑證。排程等不是由使用者直接發起的執行，此變數為空值                                                   |
| `system.idPProfile`    | 使用 Entra ID 或 Google 登入時，登入服務提供的使用者資料。選取後需再指定要使用的欄位，例如 Entra ID 的 `givenName`；使用 AI Studio 帳號或 AD 登入時為空值 |
| `system.time`          | 目前系統時間                                                                                                   |
| `system.date`          | 目前系統日期                                                                                                   |
| `system.dateTime`      | 目前系統日期與時間                                                                                                |

> * `system.account`、`system.userName`、`system.userEmail` 一律取 AI Studio 帳號的資料，不會因登入方式不同而改變。
> * 取不到值時，變數會是空值。
> * `system.userToken` 是使用者的登入憑證，只應傳給信任的工具或服務，請勿要求 Agent 把它顯示在回覆中。

#### **在指令中引用技能與工具**

在指令中提到某個技能或工具時，可以用「/」直接選取。選取後系統會記下它指向的實際項目，而不只是一段文字：項目更名後引用仍然有效，儲存時也會檢查引用是否能使用。

<figure><img src="../.gitbook/assets/instruction-slash-reference.png" alt=""><figcaption></figcaption></figure>

1. 在指令輸入框中輸入「/」。
2. 在選單的「工具」或「技能」群組中找到要引用的項目，也可以在搜尋欄輸入名稱。
3. 點擊項目，指令中會插入該項目的引用標籤。
4. 點擊「儲存」。

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>搜尋</td><td>依名稱搜尋變數、工具與技能</td></tr><tr><td>2</td><td>工具</td><td>可引用的工具</td></tr><tr><td>3</td><td>技能</td><td>可引用的技能</td></tr><tr><td>4</td><td>來源標籤</td><td>「Agent」代表已加入這個 Agent 的項目，執行時可以使用；「個人」代表你自己建立、但尚未加入這個 Agent 的技能，只有開啟<a href="liao-tian-agent.md#yin-yong-ge-ren-ji-neng">「引用個人技能」</a>時才會列出</td></tr></tbody></table>

> 注意：引用不會自動把項目加入 Agent。引用標示「個人」的項目時，請先到「工具」或「技能」將它加入這個 Agent，執行時才會生效。

**儲存時的引用檢查**

<figure><img src="../.gitbook/assets/reference-check-notification.png" alt=""><figcaption></figcaption></figure>

儲存指令時，系統會檢查每個引用。若有引用可能無法使用，畫面上方會出現「部分技能／Tool 引用可能無法使用」通知（上圖 1），列出每個引用的類型與名稱、原因，以及所在的行與欄。通知會在幾秒後自動關閉。指令仍會儲存，請依下表調整後再儲存一次，引用才會生效。排程指令中的引用也會做同樣的檢查。

| 原因                                  | 處理方式                                                                                 |
| ----------------------------------- | ------------------------------------------------------------------------------------ |
| 找不到（已刪除或 id 錯誤）                     | 項目已被刪除。請移除這個引用，或改選其他項目                                                               |
| 已停用                                 | 項目已被停用。請洽項目的管理員重新啟用，或改選其他項目                                                          |
| 沒有讀取權限                              | 你沒有這個項目的使用權限。請洽項目的管理員開啟權限                                                            |
| 沒有掛在這個 Agent 上，執行時不會生效              | 到「工具」或「技能」將這個項目加入 Agent                                                              |
| 不是你建立的，也沒有綁在這個 Agent 上，執行時不會生效      | 別人分享給你的技能不能以個人技能引用。請到「技能」將它加入 Agent                                                  |
| 這個 Agent 沒有開放個人技能，也沒有綁定這個技能，執行時不會生效 | 到「技能」將它加入 Agent，或請 Agent 管理員開啟[「引用個人技能」](liao-tian-agent.md#yin-yong-ge-ren-ji-neng) |

#### **復原先前的指令**

<figure><img src="../.gitbook/assets/image (676).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (678).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (679).png" alt=""><figcaption></figcaption></figure>

1. 點擊指令中的「版本」
2. 選擇要復原的指令
3. 並點下「復原」
4. 點擊儲存，完成設定

> **版本保留機制**\
> 指令內的版本紀錄目前沒有儲存的上限。

#### **未儲存的指令會自動暫存**

編輯指令時，內容一有改動就會暫存在這台電腦的瀏覽器中。不小心關掉視窗、重新整理網頁或瀏覽器當掉，都不會讓打到一半的指令不見；按「取消」或右上角的 X 關閉時，也不會再跳出確認視窗。

1. 再次開啟「推理參數」時，若有還沒儲存的指令，會詢問「偵測到未儲存的指令草稿，是否要還原？」。
2. 選擇還原，暫存的指令會放回編輯器，確認內容後點擊「儲存」。
3. 選擇不還原，會顯示已儲存的指令並清掉暫存，之後不再詢問。

> 注意：
>
> * 暫存只存在目前使用的瀏覽器，換電腦或清除瀏覽器資料後就沒有了。
> * 儲存成功後暫存會自動清除，再開啟時不會詢問。
> * 若暫存之後有其他人儲存了新版本的指令，開啟時會直接顯示最新版本，不會詢問還原，避免蓋掉對方的內容。

## 知識庫

### 知識庫來源

<figure><img src="../.gitbook/assets/image (680).png" alt=""><figcaption></figcaption></figure>

### 知識庫參數

詳情請見 [知識庫參數說明](liao-tian-agent.md#zhi-shi-ku-can-shu)。

<figure><img src="../.gitbook/assets/image (681).png" alt=""><figcaption></figcaption></figure>

## **工具**

使用者可以在設定中啟用 / 停用 Agent 可存取的工具。

<figure><img src="../.gitbook/assets/image (682).png" alt=""><figcaption></figcaption></figure>

> 注意：若工具已由建立者設定預設參數，加入工具時會自動帶入預設值；在此修改的數值會優先於預設值。若要套用最新的預設值，請點擊 Reset。詳情請見 [MCP - 工具預設參數](../neng-li-zhi-nan/mcp.md#gong-ju-yu-she-can-shu)。

#### **Session Memory**

<table data-search="false"><thead><tr><th width="250">工具</th><th>說明</th></tr></thead><tbody><tr><td>KV 會話短期記憶</td><td>能夠在會話期間精確地、基於鍵地儲存和檢索臨時資料。對於追蹤動態變數（例如<code>使用者名稱</code>、<code>所選方案</code>）非常有用。</td></tr><tr><td>graphiti - 新增記憶資料</td><td>將情節性資訊（例如互動或事件）儲存到知識圖譜中。</td></tr><tr><td>graphiti - 查詢記憶節點</td><td>檢索實體摘要或節點層級的記憶表示。</td></tr><tr><td>graphiti - 查詢記憶事實</td><td>在記憶圖譜中搜尋相關事實和結構化關係。</td></tr><tr><td>graphiti - 刪除實體關係</td><td>從圖譜中刪除實體之間定義的關係。</td></tr><tr><td>graphiti - 刪除事件片段</td><td>刪除記憶圖譜中的特定事件區段。</td></tr><tr><td>graphiti - 取得實體關係</td><td>檢索與特定實體相關的結構化關係。</td></tr><tr><td>graphiti - 取得事件片段</td><td>返回最近的記憶情節，以提供對話或決策背景。</td></tr><tr><td>graphiti - 清除記憶圖譜</td><td>重置整個基於圖譜的記憶系統。</td></tr></tbody></table>

> 附註：有關 Graphiti 的更多資訊，請參閱其官方網站。

#### **Academic Articles**

<table><thead><tr><th width="250">工具</th><th>使用指南</th></tr></thead><tbody><tr><td>arXiv 論文搜尋</td><td>允許使用者從 arXiv 資料庫搜尋學術論文。</td></tr><tr><td>Google Scholar 搜尋</td><td>使用 Google Scholar 搜尋學術文章和引文。</td></tr></tbody></table>

#### **Web Search**

<table data-search="false"><thead><tr><th width="250">工具</th><th>使用指南</th></tr></thead><tbody><tr><td>Serper - 網頁內容擷取</td><td>從網頁 URL 提取可讀內容。</td></tr><tr><td>Serper - Google 搜尋</td><td>執行 Google 搜尋並返回摘要結果。</td></tr><tr><td>Serper - 專利搜尋</td><td>搜尋已發布的專利和相關文件。</td></tr><tr><td>Serper - 圖片搜尋</td><td>根據文字查詢搜尋圖片。</td></tr><tr><td>Serper - 論文搜尋</td><td>使用 Google Scholar 風格的來源查詢學術論文。</td></tr><tr><td>Serper - 新聞搜尋</td><td>根據文字查詢搜尋新聞。</td></tr><tr><td>Serper - 地圖資訊搜尋</td><td>根據文字查詢搜尋地圖。</td></tr></tbody></table>

> 註：有關 Serper 的更多資訊，請參閱其官方網站。

#### **Code**

<table><thead><tr><th width="250">工具</th><th>使用指南</th></tr></thead><tbody><tr><td>執行 Python 程式碼</td><td>執行 Python 腳本或邏輯，以支援數學、資料解析或自動化等任務。</td></tr></tbody></table>

#### **Document Handling**

<table><thead><tr><th width="250">工具</th><th>使用指南</th></tr></thead><tbody><tr><td>預覽文件</td><td>在平台內以可讀格式顯示上傳的文件。</td></tr><tr><td>文件轉markdown</td><td>將文件轉換為 Markdown 格式。</td></tr></tbody></table>

#### **Other**

<table><thead><tr><th width="250">工具</th><th>使用指南</th></tr></thead><tbody><tr><td>取得目前時間</td><td>返回發出請求時的當前系統時間。</td></tr><tr><td>簡易數學式運算</td><td>在提示中執行簡單的算術運算。</td></tr><tr><td>動態思維鏈（Sequential Thinking）</td><td>將複雜問題分解為逐步思考，並可選擇修改或分支。適用於規劃、故障排除和結構化推理。</td></tr></tbody></table>

## 技能

<figure><img src="../.gitbook/assets/image (683).png" alt=""><figcaption></figcaption></figure>

透過設定不同技能，Agent 能支援更多功能與任務處理情境，例如資料存取、工具操作、流程執行或特定任務擴充。使用者可依需求配置對應的技能，提升 Agent 的應用彈性與任務處理能力。

## Agent 協作

透過此功能，使用者可建立多個 Agent 之間的合作關係，依據不同職責分工處理任務內容，提升流程彈性與整體任務處理效率。

<figure><img src="../.gitbook/assets/image (684).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (685).png" alt=""><figcaption></figcaption></figure>

除了 AI Studio 內的其他 Agent，也可以加入在「能力 → A2A」登錄的外部 Agent，讓 Agent 把問題委派給其他平台的 Agent。只能加入你有使用權限的外部 Agent；在「協作」中加入哪些外部 Agent，Agent 就只會委派給哪些。登錄與權限設定方式請參照 [A2A](../neng-li-zhi-nan/a2a.md)。

在「協作」視窗的「SubAgents」分頁中，你對某個子 Agent 有編輯權限時，該列會顯示「權限」按鈕。點擊後會開啟「（Agent 名稱）的權限」視窗，可以直接新增成員或修改成員的角色。名單和該 Agent 設定頁的「權限」分頁是同一份，變更會立即生效。

### 管理已加入的項目

知識庫、工具、技能與 Agent 協作的選單，都提供以下共同的操作方式：

* **搜尋**：工具與技能可以輸入名稱或群組名稱搜尋，結果會顯示項目所屬的群組，方便辨識同名的項目。搜尋結果只會列出你有權限使用的項目。
* **找不到某個項目**：選單只會列出你有使用權限的知識庫、工具、技能與 Agent，所以同一個 Agent 由不同人開啟設定時，看到的選項可能不一樣。找不到要加入的項目時，請洽該項目的管理員開啟你的使用權限。
* **多選移除**：勾選多個已加入的項目後，可一次將它們從 Agent 中移除。
* **我的最愛**：可將常用的技能、知識庫或工具加入我的最愛，之後可使用「我的最愛」篩選，快速找到要加入的項目。
* **項目資訊**：選單會顯示每個項目的建立者、名稱與描述，方便辨識同名項目。
* **無法使用的項目**：若已加入的項目被停用，或你沒有該項目的使用權限，該列會整列顯示為停用，將滑鼠移到該列上可查看原因。Agent 設定頁面中對應的功能區塊也會顯示提示圖示。

> 注意：Agent 管理員和 Agent 編輯者即使沒有某個知識庫、工具、技能或子 Agent 的使用權限，仍可以將該項目從 Agent 中移除。

## 護欄

護欄用於檢查並限制內容，以降低個人資料外洩、資訊安全與內容合規方面的風險。護欄分「輸入」與「輸出」兩個方向：「輸入」在內容送往模型之前檢查，「輸出」在內容回覆給使用者之前檢查。兩個方向都可以設定阻擋規則與遮罩規則。

<figure><img src="../.gitbook/assets/image (687).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (688).png" alt=""><figcaption></figcaption></figure>

護欄設定視窗分成上方的「一般」與下方的「規則設定」。設定完成後點擊「儲存」；點擊視窗左下角的「測試」，可以輸入一段內容，確認規則是否符合預期。

#### LLM 評估模型

<figure><img src="../.gitbook/assets/chat-agent-guardrail-llm-model.png" alt=""><figcaption></figcaption></figure>

護欄設定視窗上方「一般」的「LLM 評估模型」，是所有由模型判斷的規則（越獄攻擊、不當內容 (NSFW)、主題一致性、自定義提示詞）共用的模型。

* 可以選擇對話模型、內容安全模型或判斷模型。判斷模型回應快，適合用在每則訊息都要檢查的護欄，建立方式詳見[ModelHub - 判斷模型](../xi-tong-she-ding-zhi-nan/mo-xing.md#pan-duan-mo-xing)。
* 有啟用由模型判斷的規則時一定要選，否則無法儲存，畫面會提示「請選擇護欄的 LLM 評估模型。」。
* 選擇判斷模型時，若判斷模型出錯或逾時，這則內容會被擋下，不會改用其他模型判斷。

#### 規則設定

「規則設定」有「輸入」「輸出」兩個分頁，兩個分頁的設定方式相同：

1. 開啟「啟用」。「輸入」分頁的說明為「在內容送往模型之前進行檢查。」，「輸出」分頁為「在內容回覆給使用者之前進行檢查。」。關閉時，下方的設定會收起，這個方向不會檢查。
2. 視需要勾選「沿用輸出設定」（「輸入」分頁）或「沿用輸入設定」（「輸出」分頁），直接套用另一個方向的規則。勾選後，這個分頁的規則清單會變灰，無法調整。
3. 在「阻擋規則」與「遮罩規則」兩個區塊中，用規則左側的開關啟用規則，再點擊右側的齒輪設定規則內容。區塊右上角會顯示「已啟用 N 條規則」。
4. 點擊「儲存」。

個人資料這類規則通常兩個方向都會設定：在輸入端避免個人資料送進模型，在輸出端避免個人資料出現在回覆中。

> 注意：
>
> * 另一個方向還沒啟用時，不能勾選沿用，將滑鼠移到勾選框上會提示「另一個方向尚未啟用。」。
> * 某個方向被另一個方向沿用時，這個方向的「啟用」無法關閉，將滑鼠移到開關上會提示「另一個方向已沿用本方向的設定。」。要關閉時，請先到另一個方向取消沿用。兩個方向不能同時沿用對方。

#### 阻擋與遮罩

| 規則區塊 | 命中規則時                                 |
| ---- | ------------------------------------- |
| 阻擋規則 | 直接阻擋整則內容，不予輸出；適用於須完全禁止的情況             |
| 遮罩規則 | 只把命中的部分遮蔽或替換（例如將個人資料以符號取代），其餘內容仍可正常輸出 |

#### 可設定的規則

每條規則前方的標籤標示判斷方式：「Regex」以比對文字樣式的方式檢查，阻擋規則與遮罩規則都有；「LLM」由「LLM 評估模型」判斷，只有阻擋規則有。將滑鼠移到規則右側的 ⓘ 可以查看說明。

<table data-search="false"><thead><tr><th>規則</th><th width="100">類型</th><th>說明</th></tr></thead><tbody><tr><td>關鍵字</td><td>Regex</td><td>用關鍵字或正規表示式比對指定詞彙，命中即觸發</td></tr><tr><td>個人識別資訊 (PII)</td><td>Regex</td><td>偵測電話、身分證字號、地址、Email 等個人資料</td></tr><tr><td>URL 連結</td><td>Regex</td><td>偵測或限制內容中的網址，避免釣魚、惡意連結或不允許的導流</td></tr><tr><td>自定義正規表達式</td><td>Regex</td><td>依自訂的正規表達式，辨識特定格式的內容（例如特定編號格式）</td></tr><tr><td>越獄攻擊</td><td>LLM</td><td>偵測意圖繞過系統安全限制的提問，例如要求忽略既有規範、索取系統提示</td></tr><tr><td>不當內容 (NSFW)</td><td>LLM</td><td>偵測色情、暴力、仇恨等不適當內容</td></tr><tr><td>主題一致性</td><td>LLM</td><td>限制內容須符合指定的主題範圍，偏離主題即觸發</td></tr><tr><td>自定義提示詞</td><td>LLM</td><td>以文字描述要攔截的內容類型，由模型依描述判斷</td></tr></tbody></table>

#### 信心閾值

越獄攻擊、不當內容 (NSFW)、主題一致性與自定義提示詞這幾種由模型判斷的規則，點擊規則右側的齒輪後，可以設定「信心閾值」（0～100，預設 70）。模型會對內容打一個分數，**分數高於此數值才會攔截**：

| 設定       | 效果                            |
| -------- | ----------------------------- |
| 數值越低（嚴格） | 模型不用太有把握就會攔截，攔得多，但也可能誤擋正常內容   |
| 數值越高（寬鬆） | 模型要很有把握才會攔截，誤擋較少，但可能漏掉應該攔截的內容 |

滑桿下方左側標示「嚴格」、右側標示「寬鬆」，將滑鼠移到標題旁的 ⓘ 可查看說明。Agent 的護欄、「系統設定 → 配置」的系統護欄，以及工作流程的護欄節點，信心閾值的意義都相同。

> 注意：信心閾值的方向與知識庫的「最小相關性閾值」相反，知識庫的門檻是數值越高越嚴格，詳見 [知識庫參數說明](../zhi-shi-ku-zhi-nan/zhi-shi-ku-can-shu-shuo-ming.md)。

## **對話面板**

對話面板內有提示詞模板、歡迎頁面、操作選單、對話顯示以及對話控制設定。

### **提示詞模板**

在這裡新增只給這個 Agent 使用的提示詞模板。使用者對話時，可以從輸入框的提示詞模板選單「Agent 提示」分頁選用，填寫欄位後快速送出問題。

模板直接存在這個 Agent 底下，不需要先到「模板指南 → 提示詞模板」建立再綁定。所有 Agent 都能用的模板，則到「提示詞模板」頁面建立，詳見 [提示詞模板](../mu-ban-zhi-nan/ti-shi-mu-ban-guan-li.md)。

![Agent 對話面板的提示詞模板清單](../.gitbook/assets/18-prompt-template-list.jpg)

1. 開啟「對話面板」，切換到「提示詞模板」分頁。
2. 點擊「新增模板」（已有模板時為右上角的「＋」）。
3. 輸入名稱與描述，建立字段並設定提示詞。欄位與「提示詞模板」頁面相同，詳見 [提示詞模板 - 新增提示模板](../mu-ban-zhi-nan/ti-shi-mu-ban-guan-li.md#xin-zeng-ti-shi-mu-ban)。
4. 點擊「確定」。

要修改或刪除時，將滑鼠移到模板上，點擊「編輯」或「刪除」圖示；勾選多個模板後，也可以一次刪除。

> 注意：
>
> * 新增、編輯、刪除都會立即生效，不需要再按對話面板的「儲存」。刪除後無法還原。
> * 能編輯這個 Agent 的人就能管理它的提示詞模板；沒有編輯權限的人只能檢視清單。
> * 匯出、匯入或複製 Agent 時，這些提示詞模板會一起帶過去。
> * 升級到 1.18.0 時，原本綁定在這個 Agent 上的「Agent 提示」類型模板，已自動複製一份到這裡。

### **歡迎頁面**

#### **快速提問**

使用者可自行設定預設的對話內容，讓 Agent 在對話開始前提供可直接點選的提問方向，幫助使用者更快速開始互動。

<figure><img src="../.gitbook/assets/Snipaste_2026-09-26_00-40-05.png" alt=""><figcaption></figcaption></figure>

#### **開場白**

設定 Agent 的初始問候訊息。當使用者選擇此 Agent 並開始對話時，Agent 將自動先發送此訊息作為對話開場。

<figure><img src="../.gitbook/assets/Snipaste_2026-09-26_00-40-28.png" alt=""><figcaption></figcaption></figure>

### **操作選單**

<figure><img src="../.gitbook/assets/v210-chat-panel-action-menu.jpg" alt=""><figcaption></figcaption></figure>

#### **檔案處理**

開啟後允許使用者在對話輸入框上傳檔案。檔案上傳後，**Agent 會根據檔案類型和使用者的問題，自動判斷怎麼處理**，例如直接讀取檔案內容，或呼叫合適的工具。

#### 用預設工具解析 Excel

開啟後，Agent 會用系統預設的工具解析對話中的 Excel 與 CSV 附件。預設為開啟。

關閉後，Agent 會改用「執行 Python 程式碼」工具、技能或檔案轉出的文字來處理這些附件；PDF 等其他類型的附件不受影響。想讓 Agent 用程式處理較複雜的表格時可以關閉。

> 注意：建立聊天 Agent 時沒有另外指定工具，系統會自動加入「執行 Python 程式碼」工具。先前建立的 Agent 不會自動加入。

#### **Canvas**

啟用後，在對話輸入選單中顯示 Canvas 選項。

建立 Agent 時，Canvas 開關會預設為開啟。

#### GenBI

開啟後，使用者可以在對話中選擇根據工具回傳的原始資料產生 GenBI 儀表板。聊天 Agent 預設為開啟。

> 注意：管理員在[配置](../xi-tong-she-ding-zhi-nan/pei-zhi.md)中關閉「允許在對話中產生 GenBI 儀表板」時，不會出現這個開關。

### **對話顯示**

<figure><img src="../.gitbook/assets/chat-display-tab.png" alt=""><figcaption></figcaption></figure>

#### **人工互動**

<figure><img src="../.gitbook/assets/image (55).png" alt=""><figcaption></figcaption></figure>

開啟後，當 Agent 需要使用者參與決策、確認操作或提供額外資訊時，會於回覆下方顯示互動卡片（Action Card）。使用者可依需求完成互動，或略過卡片繼續對話。

#### **執行過程**

<figure><img src="../.gitbook/assets/image (54).png" alt=""><figcaption></figcaption></figure>

開啟後，Agent 每次回覆時都會顯示執行過程，包括工具執行、關鍵步驟及執行狀態，協助了解 Agent 如何完成本次任務。執行過程會隨著回覆內容同步更新，並以「執行過程」標示目前的執行進度。

#### **知識庫來源**

<figure><img src="../.gitbook/assets/image (56).png" alt=""><figcaption></figcaption></figure>

開啟後，使用者可以點擊 Agent 回覆中的知識庫引用來源，查看來源檔案。

關閉後，回覆中仍會顯示知識庫引用來源，但會變成灰色、無法點擊查看來源檔案；將滑鼠移到引用來源上，會顯示「知識庫來源已關閉，無法查看來源檔案。」。Agent 管理員與 Agent 編輯者仍可以在會話日誌中查看引用了哪些知識庫。

#### **豐富內容** <a href="#feng-fu-nei-rong" id="feng-fu-nei-rong"></a>

<figure><img src="../.gitbook/assets/Snipaste_2026-12-21_14-44-11.png" alt=""><figcaption></figcaption></figure>

開啟後，Agent 的回覆會依內容以卡片、表格、圖表與流程圖呈現，並套用主題配色，讓資訊更清楚易讀。回覆呈現的樣子請參照[對話空間 - 豐富內容](../gong-zuo-kong-jian-zhi-nan/ai-studio-gong-zuo-kong-jian-1.md#feng-fu-nei-rong)。

* 預設關閉。升級前沒有儲存過這個設定的 Agent，升級後也會是關閉，回覆會以一般文字呈現；需要時請到這裡開啟。
* 開啟後輸出成本會些微提升。
* 若外部系統透過 Agent API 取得回覆，需在 Agent API 的設定中另外開啟「豐富內容」，且呼叫端需要能渲染 HTML，詳見 [整合 - Agent API](zheng-he.md#agent-api)。

### **對話控制**

#### **引用個人技能** <a href="#yin-yong-ge-ren-ji-neng" id="yin-yong-ge-ren-ji-neng"></a>

開啟後，使用者在這個 Agent 的對話輸入框輸入「/」時，可以選自己建立、但沒有加入這個 Agent 的技能；為這個 Agent 建立排程時，指令中也可以這樣引用。例如每位業務都寫了自己的「客戶拜訪紀錄格式」技能，開啟後各自在對話中引用即可，不需要請 Agent 管理員把每個人的技能都加進 Agent。使用者的引用方式請參照[對話空間 - 引用技能與工具](../gong-zuo-kong-jian-zhi-nan/ai-studio-gong-zuo-kong-jian-1.md#yin-yong-ji-neng-yu-gong-ju)。

![對話控制中的引用個人技能](../.gitbook/assets/Snipaste_2026-12-21_14-44-50.png)

1. 開啟「對話面板」，切換到「對話控制」分頁。
2. 開啟「引用個人技能」。
3. 點擊「儲存」。

* 預設關閉，既有的 Agent 也是關閉。
* 只開放使用者**自己建立**的技能。別人分享、只有使用權限的技能不能這樣引用，要用的話請將它加入 Agent。
* 個人 MCP 工具仍不開放，工具只能用已加入這個 Agent 的。
* 關閉時，「/」選單只會列出已加入這個 Agent 的技能與工具。先前引用的個人技能會被略過，Agent 會在回覆中說明沒有用到；排程則會記在該次的執行紀錄。
* 只有聊天 Agent 有「對話控制」分頁。

## **調試預覽**

<figure><img src="../.gitbook/assets/image (691).png" alt=""><figcaption></figcaption></figure>

使用此區塊測試 Agent 回覆並據此調整設定。調試預覽中的 Canvas、網路搜尋與知識庫引用等右側面板，操作方式與工作空間相同。

### 切換與刪除測試對話

<figure><img src="../.gitbook/assets/debug-preview-sessions.png" alt=""><figcaption></figcaption></figure>

調試預覽會保留每一段測試對話。切換到 Agent 的其他設定頁面再回來，對話仍會保留，可以接續測試；也可以切換回先前的測試對話繼續提問。

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>測試對話</td><td>點擊標題旁的下拉選單，可切換到這個 Agent 的其他測試對話。對話名稱會依第一個問題自動產生，選單只會列出你自己的測試對話</td></tr><tr><td>2</td><td>刪除</td><td>將滑鼠移到選單中的對話上，點擊垃圾桶圖示即可刪除</td></tr><tr><td>3</td><td>開啟新對話</td><td>開始一段新的測試對話</td></tr><tr><td>4</td><td>對話檔案</td><td>查看這段測試對話中上傳或產生的檔案</td></tr></tbody></table>

> 注意：在調試預覽刪除測試對話，只會從選單中移除。會話日誌仍會保存這段對話的完整內容，來源標示為「除錯預覽」，詳見[會話日誌](dui-hua-ri-zhi.md)。

若測試時出現錯誤訊息，可將滑鼠移到錯誤訊息上，點擊燈泡按鈕詢問 Copilot，詳見 [遇到錯誤時詢問 Copilot](../ping-tai-zhi-nan/ai-studio-copilot.md#yu-dao-cuo-wu-shi-xun-wen-copilot)。

測試時若討論出值得重複使用的做法，也可以在調試預覽的輸入框 @ProfetAI Skill Builder，把它整理成技能，Skill Builder 會在背景執行，操作方式請參照[技能](../neng-li-zhi-nan/ji-neng.md)的「從 Agent 對話建立或改善技能」。想調整這個 Agent 的設定時，也可以 @ProfetAI Agent Builder 用對話修改，詳見 [Agent Builder](agent-builder.md)。

### **調試預覽**檔案上傳的方式

* 可點擊對話框的加號（+）上傳檔案

<figure><img src="../.gitbook/assets/image (692).png" alt=""><figcaption></figcaption></figure>

* 亦支援拖拉檔案上傳的方式

<figure><img src="../.gitbook/assets/image (693).png" alt=""><figcaption></figcaption></figure>

> 請注意：在調試預覽上傳或產生的檔案僅保留 30 分鐘。

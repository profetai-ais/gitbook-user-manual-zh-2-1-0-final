# 工作流程節點

## 簡介

工作流程系統提供多樣化的節點設計，用於構建靈活、智慧且模組化的助手。每個節點在提升系統邏輯、使用者互動以及後端整合方面都扮演著不同的角色。

<figure><img src="../.gitbook/assets/node-list.jpg" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="80">項目</th><th width="160">節點名稱</th><th>在工作流程中的用途</th></tr></thead><tbody><tr><td>1</td><td>知識</td><td>從內部知識庫或文件資料庫中檢索相關資訊。</td></tr><tr><td>2</td><td>LLM</td><td>使用語言模型（例如 GPT-5.2 Thinking/GPT-5.2 Instant/Gemini 3）執行提示，根據當前輸入生成或推理結果。</td></tr><tr><td>3</td><td>回覆</td><td>定義使用者實際看到的內容 — 輸出並顯示助手的回覆。</td></tr><tr><td>4</td><td>註解</td><td>在畫布上添加內部註解或標註 — 不與實際邏輯相連。</td></tr><tr><td>5</td><td>變數</td><td>擷取、儲存或轉換前一步驟的數值，以供後續節點使用。</td></tr><tr><td>6</td><td>護欄</td><td>可在流程中檢查與限制內容，協助降低個人資料外洩、資訊安全與法遵相關風險，讓輸出內容更符合使用規範與管理需求。</td></tr><tr><td>7</td><td>人工輸入</td><td>等待使用者選擇後，依選擇的操作繼續執行對應的分支。</td></tr><tr><td>8</td><td>分叉</td><td>描述資料在各節點間的流向與順序，讓任務可被自動化執行。</td></tr><tr><td>9</td><td>合併</td><td>把不同分支的輸出收斂到同一個節點，統一交給後續節點處理。</td></tr><tr><td>10</td><td>分類</td><td>根據預先定義的邏輯或基於模型的分類，自動為輸入加上標籤或引導路徑。</td></tr><tr><td>11</td><td>條件分支</td><td>依 IF、ELIF、ELSE 的條件判斷結果，將流程導向對應的分支。</td></tr><tr><td>12</td><td>迴圈</td><td>讓框內的節點重複執行，直到符合終止條件、達到最大迴圈次數或執行到結束迴圈為止。</td></tr></tbody></table>

## **知識**

從內部知識庫或文件資料庫中檢索相關資訊。

<div align="center" data-with-frame="true"><figure><img src="../.gitbook/assets/image (140).png" alt="" width="375"><figcaption></figcaption></figure></div>

<table><thead><tr><th width="80">項目</th><th width="160">功能名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>知識檢索</td><td>Input 的內容（輸入「/」選擇 query 為使用者的問題）</td></tr><tr><td>2</td><td>知識庫參考</td><td>選擇所需的知識庫</td></tr><tr><td>3</td><td>檢索參數</td><td>參考<a href="../zhi-shi-ku-zhi-nan/zhi-shi-ku-can-shu-shuo-ming.md">知識庫參數說明</a></td></tr></tbody></table>

## **LLM**

使用語言模型（例如 GPT-5.2 Thinking/GPT-5.2 Instant/Gemini 3）執行提示，根據當前輸入生成或推理結果。

<div data-with-frame="true"><figure><img src="../.gitbook/assets/image (98).png" alt="" width="300"><figcaption></figcaption></figure></div>

<table data-search="false"><thead><tr><th width="80">項目</th><th width="160">功能名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>節點名稱</td><td>輸入節點名稱，以利識別</td></tr><tr><td>2</td><td>推論參數</td><td>點擊齒輪開啟推論參數視窗：「參數」分頁可更換模型，並調整溫度、Top P、思考程度、最大 Token 數等；「指令」分頁可設定系統提示詞。詳見<a href="liao-tian-agent.md#tui-lun-can-shu">聊天 Agent - 推論參數</a></td></tr><tr><td>3</td><td>模型</td><td>顯示節點目前使用的語言模型。要更換模型時，點擊 2 的齒輪</td></tr><tr><td>4</td><td>上下文</td><td>輸入要交給模型處理的內容，輸入「/」可插入變數，例如 <code>start.query</code>（使用者的問題）</td></tr><tr><td>5</td><td>使用節點檔案</td><td>選擇 LLM 可以取用哪些前面節點的檔案。已選擇檔案時，齒輪右上角會顯示數量</td></tr><tr><td>6</td><td>知識</td><td>選擇可用的知識來源與檢索參數，詳見<a href="liao-tian-agent.md#zhi-shi-ku">聊天 Agent - 知識庫</a></td></tr><tr><td>7</td><td>工具</td><td>啟用並設定可用的工具，詳見<a href="liao-tian-agent.md#gong-ju">聊天 Agent - 工具</a></td></tr><tr><td>8</td><td>技能</td><td>讓 AI 能夠執行任務並呼叫工具，詳見<a href="../neng-li-zhi-nan/ji-neng.md">技能</a></td></tr><tr><td>9</td><td>協作</td><td>加入其他 Agent 協同處理，詳見<a href="liao-tian-agent.md#agent-xie-zuo">聊天 Agent - Agent 協作</a>。工作流程模板無法設定此項目，請在 Agent 的工作流程中設定</td></tr><tr><td>10</td><td>參考記憶</td><td>啟用後，LLM 回覆時會參考已儲存的記憶。記憶的儲存方式請參照<a href="ji-yi.md">記憶</a></td></tr><tr><td>11</td><td>Canvas</td><td>啟用後，此節點可使用 Canvas 呈現視覺化內容</td></tr><tr><td>12</td><td>GenBI</td><td>啟用後，使用者在對話中開啟「GenBI」時，此節點可產生 GenBI 儀表板。GenBI 與 Canvas 只能擇一啟用，開啟其中一個時，另一個會自動關閉。系統管理員開啟 GenBI 功能後才會顯示此項目，詳見<a href="../gong-zuo-zhi-nan/bi-yi-biao-ban.md">GenBI</a></td></tr><tr><td>13</td><td>綁定資料來源</td><td>綁定資料來源後，此節點才能查詢真實資料產生 GenBI 儀表板。開啟時若還沒綁定，會直接開啟選擇資料來源的視窗；之後可點擊右側齒輪更換</td></tr><tr><td>14</td><td>上下文視窗</td><td>啟用後，模型產生回答時會參考近期的歷史對話。「視窗大小」可設定 1～50，數值越大，可參考的對話越多，詳見<a href="liao-tian-agent.md#shang-xia-wen-shi-chuang">聊天 Agent - 上下文視窗</a></td></tr></tbody></table>

### 結構化輸出

需要讓後續節點直接使用 LLM 回答中的某個值（例如分數、是否通過）時，可以在 LLM 設定面板最下方的「結構化輸出」定義欄位。定義欄位後，模型會以 JSON 輸出這些欄位，下游節點可依類型引用各欄位，例如用變數節點累加 Number 欄位。

<figure><img src="../.gitbook/assets/02_gong-zuo-liu-cheng-jie-dian_llm-structured-output.png" alt=""><figcaption></figcaption></figure>

1. 點擊「結構化輸出」右側的「＋」新增欄位。
2. 輸入「欄位名稱」，選擇類型（String、Number 或 Boolean），並在「描述」說明這個欄位要放什麼內容。描述會一起交給模型參考，可以不填。
3. 在後續節點輸入「/」，即可在這個 LLM 節點底下選用各欄位，例如「LLM 名稱.{score}」。

* 欄位名稱須以英文字母或底線開頭，只能包含英文字母、數字與底線，不可重複，也不可使用 `result`、`usage`、`executionTime`、`files`。
* 定義欄位後，「LLM 名稱.{result}」仍可使用，內容是模型回傳的完整 JSON 文字。
* 使用的模型不保證能照格式輸出時，欄位清單上方會顯示「此模型不保證輸出格式，格式不符時會多呼叫一次。」
* 模型的輸出不符合欄位定義時，系統會請模型重新輸出 1 次；仍不符合時，工作流程會停止並顯示錯誤。如果這次回答有使用工具，不會重新輸出，直接停止。

## **回覆**

Response Node 用於定義 **Agent 的最終輸出內容**，負責將流程中整理完成的結果，回傳給使用者或作為後續系統輸出的回應。

<div data-with-frame="true"><figure><img src="../.gitbook/assets/image (142).png" alt="" width="246"><figcaption></figcaption></figure></div>

<table><thead><tr><th width="80">項目</th><th width="160">功能名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>節點名稱</td><td>輸入節點名稱，以利識別</td></tr><tr><td>2</td><td>說明</td><td>可填寫此節點的用途說明</td></tr><tr><td>3</td><td>配置變數</td><td>輸入/以配置變數</td></tr></tbody></table>

回覆節點不能放在迴圈內，請放在迴圈之後，引用迴圈的變數輸出結果。

回覆節點位於回接形成的循環中，或由分叉的多條分支直接連入時，可能會執行多次，設定面板上方會顯示提示：

* 在循環中重複執行時，只保留最後一次的回答。需要累積內容時，請先用變數節點累加，再於循環外輸出。
* 多條分支同時到達時，可能各留下一筆回答。需要合併成一筆時，請先接合併節點。

回接的說明請參考[工作流程](bian-ji-gong-zuo-liu-cheng.md)的「多條連線與回接」。

## **註解**

在畫布上添加內部註解或標註 — 不與實際邏輯相連。

<div data-with-frame="true"><figure><img src="../.gitbook/assets/image (143).png" alt="" width="249"><figcaption></figcaption></figure></div>

<table><thead><tr><th width="80">項目</th><th width="160">功能名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>節點名稱</td><td>輸入節點名稱，以利識別</td></tr><tr><td>2</td><td>備註</td><td>輸入備註內容以供後續識別</td></tr></tbody></table>

## **變數**

擷取、儲存或轉換前一步驟的數值，以供後續節點使用。

<div data-with-frame="true"><figure><img src="../.gitbook/assets/01_gong-zuo-liu-cheng-jie-dian_variable.png" alt=""><figcaption></figcaption></figure></div>

設定面板的「更新列」中，每一列更新一個變數，一個變數節點可以一次更新多個變數。點擊「更新列」右側的「＋」可以新增一列；每一列右上角可以上移、下移或刪除該列（只剩一列時無法刪除）。

<table><thead><tr><th width="80">項目</th><th width="200">功能名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>全域變數</td><td>選擇這一列要更新的全域變數（例如：<code>global.age</code>）。變數節點放在迴圈內時，這個欄位會顯示為「目標變數」，選單分成「迴圈變數」與「全域變數」兩組</td></tr><tr><td>2</td><td>值</td><td>「操作」要使用的值。可以直接輸入，或輸入「/」引用前面節點的輸出或其他變數</td></tr></tbody></table>

每一列還要選擇「操作」，可選的操作依變數的類型而定。全域變數的類型在[工作流程](bian-ji-gong-zuo-liu-cheng.md)的「編輯全域變數」中設定，迴圈變數的類型在下方「迴圈變數」中設定：

<table><thead><tr><th width="160">類型</th><th>可選的操作</th></tr></thead><tbody><tr><td>Number</td><td>設為、增加、減少</td></tr><tr><td>String</td><td>設為、追加</td></tr><tr><td>Boolean</td><td>設為</td></tr></tbody></table>

* **設為**：把變數改成填入的值。
* **增加**、**減少**：在變數目前的數字上加上或減去填入的值，減少後可以小於 0。
* **追加**：以換行接在目前內容後面；目前為空時直接設為此值。
* Number 與 Boolean 的值只能填固定值（Number 需為數字，Boolean 為 `true` 或 `false`），或引用一個類型相同的變數；String 可以混合文字與多個變數。引用了類型不同的變數時，該列下方會顯示「只能引用型別相同的變數。」

執行時的規則：

* 各列依序執行，後面的列讀得到前面的列更新後的新值。例如第 1 列把 `global.count` 增加 1，第 2 列再引用 `global.count` 時，拿到的是加完之後的值。
* 同一個變數可以出現在多列，這些列下方會提示「此變數在第 1, 3 列都會更新。」，不影響儲存。
* 任一列執行失敗時，整個節點的更新都不會生效，工作流程會停止並顯示錯誤。

變數節點放在迴圈內時，「目標變數」可選擇所屬迴圈的迴圈變數（例如「迴圈名稱.{draft}」）或現有的全域變數，用來在每一輪更新迴圈變數的值。詳見下方「迴圈」。

## 護欄

在流程中檢查並限制內容，可依設定進行阻擋或遮罩，以降低個人資料外洩、資訊安全與內容合規風險。

<figure><img src="../.gitbook/assets/03_gong-zuo-liu-cheng-jie-dian_guardrails.png" alt=""><figcaption></figcaption></figure>

<table><thead><tr><th width="80">項目</th><th width="160">功能名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>配置變數</td><td>輸入/以配置變數</td></tr><tr><td>2</td><td>LLM 評估模型</td><td>所有由模型判斷的規則（越獄攻擊、不當內容、主題一致性、自定義提示詞）共用的模型，可選對話模型、內容安全模型或判斷模型。啟用了這類規則卻沒有選模型時，執行到這個節點會失敗</td></tr><tr><td>3</td><td>阻擋/遮罩</td><td>選擇護欄運作的模式</td></tr><tr><td>4</td><td>類別</td><td>依照不同的類型選擇阻擋/遮罩的內容</td></tr></tbody></table>

## **分類**

根據預先定義的邏輯或基於模型的分類，自動為輸入加上標籤或引導路徑。

<div data-with-frame="true"><figure><img src="../.gitbook/assets/image (146).png" alt="" width="375"><figcaption></figcaption></figure></div>

<table><thead><tr><th width="80">項目</th><th width="160">功能名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>模型</td><td>更換節點所使用的語言模型</td></tr><tr><td>2</td><td>上下文</td><td>Input 的內容（輸入「/」選擇 query 為使用者的問題）</td></tr><tr><td>3</td><td>類別</td><td>將問題分類。節點不再提供預設類別，請依需求自行新增類別</td></tr></tbody></table>

> 開啟含有分類節點的既有工作流程時，原本的「預設」類別會自動改為「其他」，儲存後即以新格式保存，原本連接的分支不受影響。

## 分叉

描述資料在各節點間的流向與順序，讓任務可被自動化執行。

<div data-with-frame="true"><figure><img src="../.gitbook/assets/image (147).png" alt="" width="375"><figcaption></figcaption></figure></div>

<table><thead><tr><th width="80">項目</th><th width="160">功能名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>分支</td><td>檢視目前分支數量</td></tr><tr><td>2</td><td>分支狀態</td><td>檢視目前分支狀態</td></tr></tbody></table>

## 合併

把不同分支的輸出收斂到同一個節點，統一交給後續節點處理。

<div data-with-frame="true"><figure><img src="../.gitbook/assets/image (148).png" alt="" width="375"><figcaption></figcaption></figure></div>

<table><thead><tr><th width="80">項目</th><th width="160">功能名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>等待</td><td>檢視等待的節點數量</td></tr><tr><td>2</td><td>輸入狀態</td><td>檢視目前輸入狀態</td></tr><tr><td>3</td><td>等待超時</td><td>設定等待超時</td></tr></tbody></table>

## 迴圈

讓框內的節點重複執行，直到符合迴圈終止條件、達到最大迴圈次數，或執行到結束迴圈為止，再從迴圈右側的出口繼續執行後續節點。適合需要反覆修改或反覆檢查的流程，例如反覆精簡一段文字，直到執行指定輪數為止。

<div data-with-frame="true"><figure><img src="../.gitbook/assets/image (96).png" alt="" width="300"><figcaption></figcaption></figure></div>

<table><thead><tr><th width="80">項目</th><th width="160">功能名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>迴圈變數</td><td>點擊「＋」新增。迴圈內共用的變數，每一輪結束後保留目前的值，下一輪接著使用；迴圈內的節點與迴圈後的節點都能引用</td></tr><tr><td>2</td><td>迴圈終止條件</td><td>選填。點擊「＋」新增條件，每一輪執行完後判斷，條件成立就離開迴圈</td></tr><tr><td>3</td><td>AND／OR</td><td>有兩個以上的條件時，點擊切換組合方式：「AND」為全部條件成立才離開，「OR」為任一條件成立就離開</td></tr><tr><td>4</td><td>最大迴圈次數</td><td>可設定 1～100，預設為 10。達到次數後，即使終止條件尚未成立也會離開迴圈，避免無止盡執行</td></tr></tbody></table>

### 新增迴圈

從節點清單將「迴圈」拖放到編輯區，或點擊節點右側尚未連接的連接點，從選單中選擇「迴圈」。迴圈是一個框，框內預設已有開始迴圈、LLM 與結束迴圈三個節點（下圖為範例迴圈，另外加入了一個變數節點）：

<figure><img src="../.gitbook/assets/loop-structure.jpg" alt=""><figcaption></figcaption></figure>

<table><thead><tr><th width="80">項目</th><th width="160">名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>新增節點</td><td>在迴圈內新增節點。也可以點擊迴圈內節點右側尚未連接的連接點快速新增；空間不足時，迴圈框會自動加大</td></tr><tr><td>2</td><td>開始迴圈</td><td>每一輪都從這裡開始執行，無法刪除</td></tr><tr><td>3</td><td>LLM</td><td>預設已與開始迴圈連接，可修改設定、替換或刪除</td></tr><tr><td>4</td><td>結束迴圈</td><td>執行到這個節點時立即離開迴圈。預設沒有連接，需要時再接上；不需要時可刪除</td></tr><tr><td>5</td><td>入口</td><td>從前面的節點連到迴圈左側的入口</td></tr><tr><td>6</td><td>出口</td><td>迴圈結束後，由右側的出口繼續執行後續節點</td></tr></tbody></table>

* 開始迴圈與結束迴圈在畫面上只顯示圖示，滑鼠移到圖示上會顯示名稱。
* 拖曳迴圈框的右下角可以調整大小。
* 迴圈內的節點不能直接連到迴圈外的節點，請由迴圈的入口進入、出口離開。

迴圈內可放的節點：知識、LLM、註解、變數、護欄、人工輸入、分叉、合併、分類、條件分支、結束迴圈。**回覆**與**迴圈**不能放在迴圈內。

迴圈內的分類與條件分支，每個出口都必須連接，工作流程才能儲存。

### 迴圈設定

#### 迴圈變數

<table><thead><tr><th width="160">欄位</th><th>說明</th></tr></thead><tbody><tr><td>變數名稱</td><td>僅限英文字母、數字與底線，且不可以數字開頭；同一個迴圈內不可重複，也不可使用系統保留的 <code>executedRounds</code>、<code>exitReason</code></td></tr><tr><td>類型</td><td>String、Number、Boolean</td></tr><tr><td>值</td><td>變數的初始值，第一次進入迴圈時設定一次。可直接輸入固定值（Number 需為數字，Boolean 為 <code>true</code> 或 <code>false</code>），或輸入「/」引用迴圈外、類型相同的變數，例如 <code>start.query</code></td></tr></tbody></table>

要在每一輪更新迴圈變數，請在迴圈內加入變數節點，「目標變數」選擇「迴圈名稱.{變數名稱}」。

#### 迴圈終止條件

每個條件由「變數名稱」、「條件」與「值」組成：

* **變數名稱**：可選擇系統變數、全域變數、此迴圈的變數（含 `executedRounds`），以及迴圈內節點的輸出，限 String、Number、Boolean 類型。
* **條件**：依變數類型提供不同的選項：

<table><thead><tr><th width="160">類型</th><th>可用的條件</th></tr></thead><tbody><tr><td>Number</td><td>=、≠、>、&#x3C;、≥、≤</td></tr><tr><td>String</td><td>=、≠、包含、不包含、開頭為、結尾為、為空、不為空</td></tr><tr><td>Boolean</td><td>=、≠（值選擇 <code>true</code> 或 <code>false</code>）</td></tr></tbody></table>

* **值**：要比較的固定值。條件選擇「為空」或「不為空」時不需要填寫。

注意事項：

* 每一輪執行完後才判斷條件，因此迴圈至少會執行一輪。
* 文字比較會區分大小寫，前後的空白也會一併比較。
* 不設定終止條件時，迴圈只會在達到最大迴圈次數或執行到結束迴圈時離開，可用來固定執行指定的輪數。
* 條件引用的變數被改名或刪除時，該變數會顯示為紅色刪除線，需要重新選擇。

### 可引用的變數

迴圈有兩個系統提供的變數，不需要另外設定：

<table><thead><tr><th width="240">變數</th><th width="100">類型</th><th>說明</th></tr></thead><tbody><tr><td><code>迴圈名稱.{executedRounds}</code></td><td>Number</td><td>在迴圈內為目前第幾輪（第一輪為 1）；在迴圈之後為總共執行的輪數</td></tr><tr><td><code>迴圈名稱.{exitReason}</code></td><td>String</td><td>離開迴圈的原因，只有迴圈之後的節點可以引用：<br>• <code>CONDITION_MET</code>：迴圈終止條件成立<br>• <code>MAX_COUNT_REACHED</code>：達到最大迴圈次數<br>• <code>EXIT_LOOP</code>：執行到結束迴圈</td></tr></tbody></table>

最後一輪同時符合終止條件且達到最大迴圈次數時，離開原因記為 `CONDITION_MET`。

不同位置的節點，輸入「/」時可選用的變數不同：

<table><thead><tr><th width="200">位置</th><th>可引用的變數</th></tr></thead><tbody><tr><td>迴圈內的節點</td><td>系統變數、全域變數、Start 的變數、迴圈前面節點的輸出、此迴圈的變數與 <code>executedRounds</code>，以及同一輪中前面節點的輸出</td></tr><tr><td>迴圈之後的節點</td><td>系統變數、全域變數、Start 的變數、迴圈前面節點的輸出、此迴圈的變數（最終值）、<code>executedRounds</code> 與 <code>exitReason</code></td></tr></tbody></table>

{% hint style="info" %}
迴圈之後的節點無法直接引用迴圈內節點的輸出。需要使用時，請在迴圈內用變數節點把結果寫入迴圈變數，再於迴圈之後引用該迴圈變數。
{% endhint %}

### 範例：反覆精簡一段文字

以下範例讓 LLM 反覆精簡使用者輸入的文字，執行 3 輪後輸出結果。圖中標註 1 為迴圈內的 LLM、2 為變數節點、3 為回覆節點。

<figure><img src="../.gitbook/assets/loop-example.jpg" alt=""><figcaption></figcaption></figure>

<div data-with-frame="true"><figure><img src="../.gitbook/assets/loop-example-result.jpg" alt="" width="375"><figcaption><p>調試預覽的回覆結果</p></figcaption></figure></div>

1. 將「Start」節點連接到迴圈左側的入口。
2. 點擊迴圈標題開啟設定，在「迴圈變數」新增一列：變數名稱輸入 `draft`，類型選擇 String，值輸入「/」選擇 `start.query`。
3. 在「迴圈終止條件」新增一列：變數名稱選擇「迴圈名稱.{executedRounds}」，條件選擇「≥」，值輸入 `3`。「最大迴圈次數」設為 5。
4. 點擊迴圈內的 LLM，在上下文輸入改寫指示（例如「將以下文字改寫得更簡短清楚，只回覆改寫後的內容：」），並輸入「/」插入「迴圈名稱.{draft}」。
5. 點擊 LLM 右側的連接點，新增「變數」節點。「目標變數」選擇「迴圈名稱.{draft}」，「操作」維持「設為」，值輸入「/」插入「LLM 名稱.{result}」。
6. 將迴圈右側的出口連接到回覆節點，在回覆中插入「迴圈名稱.{draft}」，也可以插入 `executedRounds` 與 `exitReason` 確認執行結果。
7. 儲存後開啟調試預覽並送出一段文字。回覆會顯示精簡後的文字，執行輪數為 3，離開原因為 `CONDITION_MET`。

在對話中展開處理步驟，可以看到每一輪依序執行的節點。

### 儲存時的檢查

儲存工作流程時，若有以下情況，系統會顯示警告並開啟出錯節點的設定：

* 迴圈變數的名稱未填、格式錯誤、使用保留字或重複，或初始值與類型不符、引用了無法使用的變數
* 節點引用了已改名或刪除的迴圈變數
* 迴圈終止條件未設定完整，例如未選擇變數、缺少值，或值與類型不符
* 迴圈內的分類或條件分支有出口尚未連接

## **人工輸入**

在流程中暫停並顯示訊息與操作按鈕，等待使用者選擇後，依選擇的操作繼續執行對應的分支。也可以指定由其他人確認，適合需要主管或負責人核准後才能繼續的流程。

<div data-with-frame="true"><figure><img src="../.gitbook/assets/Frame 343.png" alt="" width="300"><figcaption></figcaption></figure></div>

<table><thead><tr><th width="80">項目</th><th width="160">功能名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>訊息</td><td>顯示給回覆者的訊息內容，輸入/以配置變數。各操作的補充說明也請寫在這裡</td></tr><tr><td>2</td><td>使用者操作</td><td>設定可選擇的操作，每個操作只需填寫一個值（限 100 字），內容會顯示在按鈕上，同時也是分支判斷的值。至少需設定一個操作</td></tr><tr><td>3</td><td>確認者</td><td>選擇由誰回覆，流程會等待確認者回覆後才繼續：<br>• <strong>目前使用者</strong>：由目前在對話中與 Agent 互動的使用者回覆<br>• <strong>指定使用者</strong>：由選擇的使用者回覆，不論目前是誰在與 Agent 對話。需選擇一位確認者，可以是自己或其他人</td></tr><tr><td>4</td><td>通知</td><td>系統通知預設開啟且無法關閉，流程開始等待回覆時會通知確認者。可另外勾選「E-mail 通知」，同時以 E-mail 通知確認者</td></tr><tr><td>5</td><td>逾時</td><td>設定等待時長與單位（秒、分鐘、小時、天），未在時限內回覆時，流程由逾時出口繼續</td></tr></tbody></table>

{% hint style="info" %}
操作文字會直接顯示在按鈕上，建議簡短明確，以一到兩行為限。按鈕不提供滑鼠停留時的說明，若需要解釋各操作的意思，請寫在「訊息」中。
{% endhint %}

每個使用者操作在節點上都會產生一個對應的出口，另外固定有一個**逾時**出口。所有出口都必須連接到後續節點，工作流程才能儲存。

<figure><img src="../.gitbook/assets/image (7).png" alt=""><figcaption></figcaption></figure>

後續節點可輸入/選擇「節點名稱.{selected}」，取得使用者所選操作的值；流程由逾時出口繼續時，此值為空白。

### 由誰回覆

「確認者」的設定決定由誰回覆人工輸入節點。不論選擇哪一種，流程開始等待回覆時，都會以系統通知提醒確認者。

<table><thead><tr><th width="240">設定</th><th>回覆方式</th></tr></thead><tbody><tr><td>目前使用者</td><td>由正在與 Agent 對話的使用者回覆，可直接在對話中的卡片上回覆，也可從通知回覆</td></tr><tr><td>指定使用者，且確認者就是正在對話的使用者</td><td>可直接在對話中的卡片上回覆，也可從通知回覆</td></tr><tr><td>指定使用者，且確認者不是正在對話的使用者</td><td>卡片會顯示「正在等待 ○○ 回覆」，對話中的使用者無法回覆，需等待確認者從通知回覆</td></tr></tbody></table>

選擇「指定使用者」時，不論是誰在與 Agent 對話，都會由同一位確認者回覆。例如將確認者設為主管，任何人執行到這個節點時，都需要等待主管確認後流程才會繼續。

確認者不需要擁有該 Agent 的權限也能回覆：沒有權限的確認者仍可直接在系統通知或 E-mail 中點選操作回覆，但無法回到對話。

### 對話中的卡片

流程執行到人工輸入節點時，對話中會顯示包含訊息、操作按鈕與到期時間的卡片，回覆後，流程即依所選操作的出口繼續執行。

<figure><img src="../.gitbook/assets/image (1).png" alt=""><figcaption><p>人工輸入節點觸發</p></figcaption></figure>

<figure><img src="../.gitbook/assets/image (2).png" alt=""><figcaption><p>人工輸入節點逾時</p></figcaption></figure>

* 等待回覆期間，同一對話無法傳送新的訊息，需等待回覆完成
* 卡片狀態包含「等待回覆」、「已回答」、「已逾時」與「已取消」；有指定確認者時，等待中的卡片會顯示「等待（確認者名稱）回覆」。已回答但流程尚未接續執行時，卡片會顯示「等待中」。狀態標籤會完整顯示，不會被截斷
* 重新開啟對話後，等待中的卡片仍會保留，可繼續回覆
* 等待期間停止回應時，卡片會顯示為已取消，流程不再繼續
* 確認者可直接在系統通知上點選操作回覆，也可點選「回到對話」回到原對話回覆。回覆後通知上的操作按鈕會收起；逾時或取消後，通知上的操作按鈕將無法再點選。通知的顯示方式請參考[系統通知](../ping-tai-zhi-nan/xi-tong-tong-zhi.md)
* 勾選「E-mail 通知」時，確認者也可以直接在信中回覆，請參考下方「E-mail 通知」
* 透過 Agent 協作呼叫含有人工輸入節點的工作流程 Agent，目前尚不支援

### E-mail 通知

勾選「E-mail 通知」後，流程開始等待回覆時，確認者會收到一封由 Profet AI AIS（ais@profetai.com）寄出的通知信，不必開啟 AIS 也能直接在信中選擇操作回覆。

<figure><img src="../.gitbook/assets/image (3).png" alt=""><figcaption><p>人工輸入節點的 E-mail 通知</p></figcaption></figure>

通知信包含以下內容：

<table><thead><tr><th width="160">項目</th><th>說明</th></tr></thead><tbody><tr><td>主旨</td><td>格式為「【Agent 名稱】需要您的回覆：節點中設定的訊息」</td></tr><tr><td>內文</td><td>顯示 Agent 名稱、需要確認的事項與節點中設定的訊息</td></tr><tr><td>回覆期限</td><td>「到期時間」後方顯示回覆期限，目前以 UTC 時間顯示。超過期限後，流程會由逾時出口繼續</td></tr><tr><td>操作按鈕</td><td>與節點中設定的使用者操作相同，點選即可送出回覆</td></tr></tbody></table>

<figure><img src="../.gitbook/assets/image (5).png" alt=""><figcaption><p>回覆成功</p></figcaption></figure>

<figure><img src="../.gitbook/assets/image (6).png" alt=""><figcaption><p>回覆失敗</p></figcaption></figure>

操作方式：

1. 開啟通知信，確認需要處理的事項與回覆期限。
2. 點選信中的其中一個操作按鈕。送出回覆前需登入 AIS。
3. 瀏覽器會開啟結果頁面。顯示「已送出」代表回覆成功，流程會依所選操作繼續執行。
4. 點選「回到首頁」可回到 AIS 首頁。

若結果頁面顯示錯誤訊息，例如「The selected human input action does not exist.」，代表這次回覆沒有送出。可回到 AIS 的對話中確認卡片目前的狀態，例如是否已逾時、已取消，或已透過其他方式回覆。

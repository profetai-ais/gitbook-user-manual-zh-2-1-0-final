# 管理 Agent

## **Agent 的種類**

<figure><img src="../.gitbook/assets/image (659).png" alt=""><figcaption></figcaption></figure>

* **聊天 Agent** ：透過基礎問答直接與內部或外部大語言模型互動。建立時的「Agent 類型」選項名稱為「對話」。
* **工作流程 Agent**：可編排工作流程處理複雜的應用場景。

## **建立 Agent**

<figure><img src="../.gitbook/assets/image (663).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (694).png" alt=""><figcaption></figcaption></figure>

1. 點擊畫面右上方的「新增」按鈕，選擇「Agent」
2. 在彈出視窗中選擇「Agent 類型」
3. 「名稱」欄位中輸入Agent 名稱後點擊右側按鈕建立多語言標籤，請參閱 [多國語言設定](guan-li-agent.md#duo-guo-yu-yan-she-ding)
4. 「描述」欄位中輸入Agent 描述後點擊右側按鈕建立多語言標籤，請參閱 [多國語言設定](guan-li-agent.md#duo-guo-yu-yan-she-ding)
5. 點擊「標籤」選單選擇此 Agent 要帶入的標籤
6. 點擊「模型」選單選擇此 Agent 使用的大語言模型，可輸入關鍵字搜尋模型
7. 點擊「儲存」按鈕完成新增，系統自動進入 Agent 編輯畫面讓使用者完成設定

> 注意：Agent 建立後，「Agent 類型」無法變更；「模型」則可以在推理參數中隨時更換。

### 用對話建立 Agent

點擊「新增」後選擇「透過 Agent」，會進入工作空間和 ProfetAI Agent Builder 對話，用描述需求的方式建立或修改 Agent。詳見 [Agent Builder](agent-builder.md)。

### 多國語言設定 <a href="#duo-guo-yu-yan-she-ding" id="duo-guo-yu-yan-she-ding"></a>

<figure><img src="../.gitbook/assets/image (749).png" alt=""><figcaption></figcaption></figure>

1. 點擊畫面的「地球」按鈕進行自動翻譯，使用者也可以手動編輯內容
2. 自動翻譯完成後點擊「確定」按鈕，儲存內容

> 注意：「模型」選單中的大語言模型選項請依實際安裝環境的配置為主，說明文件內呈現的選項僅供參考。

## 快速編輯 Agent

<figure><img src="../.gitbook/assets/image (48).png" alt=""><figcaption></figcaption></figure>

在 Agent 清單中點擊該列的編輯按鈕，會開啟快速編輯視窗，可修改名稱、描述、標籤，並直接切換「發布」開關。其他設定（例如推理參數、知識庫、工具）請點擊 Agent 名稱進入 Agent 內頁設定。

## 複製 Agent

<figure><img src="../.gitbook/assets/image (47).png" alt=""><figcaption></figcaption></figure>

1. 在 Agent 清單中，將滑鼠移到要複製的 Agent 列上，點擊「更多」，選擇「複製」。只有對這個 Agent 有編輯權限的人，才看得到「更多」選單。
2. 確認視窗會自動帶入原 Agent 的名稱，可直接修改成新的名稱，方便與原本的 Agent 區分。
3. 點擊確認後建立複製的 Agent；點擊取消則不會建立。

> 注意：複製時只會帶上你有使用權限的技能與子 Agent 綁定，沒有權限的綁定不會帶到複本。

## 查看使用中的 Agent

<figure><img src="../.gitbook/assets/agent-in-use-button.png" alt=""><figcaption></figcaption></figure>

Agent 可以在其他 Agent 的「協作」中被加入，當作子 Agent 使用。修改或刪除 Agent 前，可以先確認它被哪些 Agent 使用，避免影響這些 Agent 的回覆。

將滑鼠移到 Agent 清單的任一列，點擊「使用中的 Agent」按鈕，可查看目前有哪些 Agent 把這個 Agent 當作子 Agent 使用。

> 注意：需要有這個 Agent 的編輯或刪除權限，才會看到「使用中的 Agent」按鈕。

<figure><img src="../.gitbook/assets/agent-in-use-dialog.png" alt=""><figcaption></figcaption></figure>

視窗會列出每個上層 Agent 的發布狀態、名稱、建立者，以及它使用的子 Agent（SubAgents）。沒有任何 Agent 使用時，視窗會顯示沒有資料。

### 刪除使用中的 Agent

Agent 正被其他 Agent 當作子 Agent 使用時，仍然可以刪除。刪除前，系統會列出使用它的 Agent，並提示「此 Agent 目前被下列 Agent 作為 SubAgent 使用，刪除後會自動從這些 Agent 的設定與 Workflow 中移除，並通知其擁有者。」，確認後才會刪除。

刪除後，系統會自動把它從這些 Agent 的「協作」與工作流程中移除，並通知這些 Agent 的擁有者，不需要先到各個 Agent 手動移除。Agent 正被已發布的 A2A Agent 當作子 Agent 使用時無法刪除，請先從該 A2A 移除並重新發布，或刪除該 A2A 發布，再刪除。

> 注意：同時勾選上層 Agent 與它的子 Agent 一起刪除時，一起被刪除的上層 Agent 不會列在受影響的清單中。

## 匯出 / 匯入 Agent

匯出 / 匯入功能可用於備份 Agent 設定、在不同環境間搬移設定，或快速複製相似 Agent 以降低重複設定成本。

### 匯出 Agent

<figure><img src="../.gitbook/assets/image (660).png" alt=""><figcaption></figcaption></figure>

1. 前往 Agent 清單。
2. 將滑鼠移到要匯出的 Agent 列上，點擊「更多」。
3. 選擇「匯出」，系統會下載一個 proas 檔案。

只有對這個 Agent 有編輯權限的人，才看得到「更多」選單。

> 注意：匯出的檔案只會包含你有使用權限的技能與子 Agent。

### 匯入 Agent

<figure><img src="../.gitbook/assets/image (661).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (662).png" alt=""><figcaption></figcaption></figure>

1. 點擊「新增」按鈕，選擇「從裝置」
2. 點擊欄位選擇匯入的檔案
3. 點擊「確定」匯入指定的檔案

匯入時，技能與子 Agent 的綁定只會保留「仍然存在、而且你有使用權限」的項目，其他項目不會綁定，其餘設定照常匯入。匯入成功的訊息會逐項列出被略過的項目與原因（找不到或沒有權限）。

#### 套件匯入

平台管理員開啟匯入視窗時，會看到「檔案匯入」與「套件匯入」兩個分頁。「檔案匯入」就是上方匯入單一 Agent（`.proas`）的方式；「套件匯入」可以上傳 `.zip` 套件，一次匯入一個或多個 Agent，以及它們用到的模型、知識庫、Web App、工具群組、MCP 伺服器、工具與 Agent API Key。

1. 切換到「套件匯入」，選擇 `.zip` 檔案後點擊「下一步」。
2. 在「設定」步驟填寫下表欄位後點擊「下一步」。
3. 在「預覽」步驟確認每個 Agent 會一併匯入的項目，以及「套用的設定」，再點擊「匯入」。

| 欄位        | 說明                                                                                          |
| --------- | ------------------------------------------------------------------------------------------- |
| 對話模型、嵌入模型 | 匯入後要使用的對話模型與嵌入模型                                                                            |
| 衝突處理      | 已有相同名稱的檔案時怎麼處理：「建立新檔」會以新的 ID 與系統產生的名稱另建一份；「取代」會以匯入的檔案取代現有的；「略過」會保留現有的、不匯入                   |
| 權限擁有者     | 匯入後這些項目的擁有者                                                                                 |
| 權限成員（選填）  | 一併加入的成員，並選擇成員權限：「Function 管理員」可管理成員與所有設定；「Function 協作者」可管理與編輯，但無法刪除；「Function 使用者」只能在工作區中使用 |

<figure><img src="../.gitbook/assets/agent-package-import.png" alt=""><figcaption></figcaption></figure>

> 注意：以「建立新檔」或「取代」匯入的技能會先停用，並在這個環境重新掃描。掃描結果為綠燈、而且配置頁的「[掃描後自動啟用技能](../xi-tong-she-ding-zhi-nan/pei-zhi.md#sao-miao-hou-zi-dong-qi-yong-ji-neng)」已開啟時，技能才會自動啟用；否則需要手動啟用。

套件中的 Agent 有 Readme 或維護文件時，會一併匯入，「預覽」步驟也會列出來。以「取代」匯入時，目標環境原本的 Readme 與維護文件版本紀錄都會保留，需要時可以從版本還原，詳見下方「[匯出、匯入與複製](guan-li-agent.md#hui-chu-hui-ru-yu-fu-zhi)」。

Agent 用到 MCP 工具，而且「衝突處理」選擇「建立新檔」或「取代」時，「預覽」步驟可能會出現「MCP 對應」，列出匯入檔用到的 MCP 伺服器。請為每一台選擇「接到本環境的 MCP」，系統確認選的伺服器有 Agent 需要的工具後，才能點擊「匯入」：

* 選單只列出已啟用、並已同步工具的 MCP 伺服器，可以輸入名稱搜尋。沒有可選的伺服器時，請先到 MCP 頁面建立或重新連線，等工具同步完成後再重新匯入。
* 顯示「所選的 MCP 伺服器沒有這個匯入檔需要的工具」時，請改選其他伺服器，或先到 MCP 頁面確認工具已經同步。
* 出現「MCP 標頭」時，請補填標頭的值。為了避免金鑰外流，匯出檔不包含這些值。沒有補填的標頭會是空的，匯入後這個 MCP 可能連不上，請再到 MCP 設定補上。

## 發布 Agent

<figure><img src="../.gitbook/assets/image (261).png" alt=""><figcaption></figcaption></figure>

所有類型的 Agent 首頁都共享 **基本設定** 區塊，其中包括 **啟用狀態** 的開關，以及用於更新 Agent 名稱和描述的 **設定** 按鈕。點擊設定按鈕會彈出以下對話方塊：

1. **Agent 發布狀態**：使用者可編輯 Agent 的啟用狀態，切換開關時會立即改變狀態。
2. **基本設定編輯**：能編輯最基本的名稱、描述及國際語言翻譯。

### 將 Agent 發布至工作空間

Agent 建立或儲存後，不會自動顯示在工作空間的探索。若希望工作空間內的其他使用者可以找到並使用該 Agent，必須先進入 Agent 設定，選擇「發布」並儲存設定。

* **未發布：** Agent 只會顯示在「我的 Agent」。
* **已發布：** Agent 會同時顯示在「我的 Agent」與「探索」，並顯示綠色發布燈號。

> 注意：已發布的 Agent 修改設定後，點擊「儲存」就會直接套用到所有使用者的對話，不需要重新發布。要調整正在使用中的 Agent 時，建議先用複製的 Agent 測試，確認沒問題再改回原本的 Agent。

### Agent **發布**狀態設定

<figure><img src="../.gitbook/assets/image (262).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (263).png" alt=""><figcaption></figcaption></figure>

1. 點擊發布狀態欄，打開介面
2. 點擊發布按鈕
3. 在「在工作空間對話」欄位點擊複製按鈕，可複製此 Agent 在工作空間對話視窗的網址，分享給使用者直接開啟對話
4. 點擊對話按鈕後，打開工作空間對話
5. 點擊未發佈按鈕可取消發佈

使用者透過「在工作空間對話」的網址開啟時，會進入工作空間並保留左側功能選單，詳見[工作空間概要](../gong-zuo-kong-jian-zhi-nan/ai-studio-gong-zuo-kong-jian.md)。

### 找不到 Agent 時

若在公開空間中找不到 Agent，可以依序確認：

* 前往「我的 Agent」，確認 Agent 是否仍顯示於其中。
* 開啟該 Agent 的設定頁面，確認已選擇「發布」。
* 儲存設定後，返回「工作空間 > 探索」查看。
* 若仍未顯示，可重新整理頁面，並確認 Agent 發布至正確的工作空間。

> 建立 Agent 與發布 Agent 是兩個不同的步驟。只有完成發布後，Agent 才會出現在工作空間的探索。

## 複製 Agent 設定頁網址

從 Agent 清單點進 Agent 後，畫面上方發布狀態旁有一個分享按鈕。點擊後可複製目前這個 Agent 設定頁面的網址，方便分享給其他 Agent 管理員直接開啟此設定頁。

> 注意：分享按鈕複製的是「Agent 設定頁」的網址；若要讓使用者直接開始對話，請改用發布選單中「在工作空間對話」欄位的複製按鈕。

## Agent 文件 <a href="#agent-readme" id="agent-readme"></a>

每個 Agent 可以寫兩份文件，都在「Agent 文件」視窗中撰寫：

| 文件     | 誰看得到                | 用途                                                   |
| ------ | ------------------- | ---------------------------------------------------- |
| Readme | 使用者在工作區看得到          | 寫這個 Agent 能做什麼、適合怎麼提問，會顯示在 Agent 卡片的下半部              |
| 維護文件   | 只有能編輯這個 Agent 的人看得到 | 記錄用途、架構、設計決策、待辦事項與已知問題，方便接手的人了解這個 Agent 怎麼設計、為什麼這樣設計 |

使用者在工作空間或對話畫面點擊 ⓘ 按鈕，會打開「Agent 卡片」：上方是系統依 Agent 設定自動產生的規格，下方是 Readme，詳見下方「[使用者查看 Agent 卡片](guan-li-agent.md#shi-yong-zhe-cha-kan-agent-ka-pian)」。

### 開啟 Agent 文件

<figure><img src="../.gitbook/assets/a1-agent-docs-button.jpg" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/a2-agent-docs-dialog.jpg" alt=""><figcaption></figcaption></figure>

1. 從 Agent 清單點進 Agent，點擊上方「編輯 Agent」按鈕左邊的「Agent 文件」按鈕。
2. 視窗標題下方有「Readme」與「維護文件」兩個分頁，預設停在「Readme」。分頁右側會說明這份文件誰看得到：Readme 是「使用者在工作區看得到」，維護文件是「只有能編輯這個 Agent 的人看得到」。
3. 撰寫完成後點擊「儲存」。

* 只有具備這個 Agent 編輯權限的人看得到「Agent 文件」按鈕。
* 兩個分頁都有修改時，點擊一次「儲存」會一起儲存。有還沒儲存的修改時，分頁上會標示「未儲存」。
* 切換分頁時，兩個分頁的內容與還沒儲存的修改都會保留。
* 其中一份儲存失敗時，視窗不會關閉，會提示哪一份沒存到，例如「維護文件儲存失敗，請再試一次。」。再點擊「儲存」只會送出還沒存到的那一份。

### 編寫 Readme

<figure><img src="../.gitbook/assets/a3-readme-tab.jpg" alt=""><figcaption></figcaption></figure>

1. 開啟「Agent 文件」，停在「Readme」分頁。
2. 在左側編輯器用 Markdown 撰寫內容，右側會即時顯示預覽。
3. 點擊「儲存」。

* 每個語言最多 20000 個字元，編輯器右下方會顯示目前的字數。

#### 用 AI 撰寫或改寫

<figure><img src="../.gitbook/assets/image (115).png" alt=""><figcaption></figcaption></figure>

編輯器下方的 AI 輸入列可以請 AI 幫忙：

* **生成**：編輯器是空的時，AI 會依這個 Agent 的設定寫出 Readme。輸入列可以補充提示，也可以不填直接送出。
* **改寫整份**：已有內容時，在輸入列描述想怎麼改，AI 會改寫整份 Readme。
* **改寫選取的內容**：先在編輯器選取一段文字，再描述想怎麼改，AI 只會改寫選取的部分。

AI 寫完後，編輯器下方會提醒「請確認內容未包含機密資訊。」，請檢查內容後再儲存。

#### 多國語言

<figure><img src="../.gitbook/assets/image (114).png" alt=""><figcaption></figcaption></figure>

點擊編輯器右上方的「支援語言」按鈕，可以為各個介面語言另外撰寫 Readme。

* Readme 分頁裡編輯的是預設內容；使用者的介面語言沒有另外撰寫時，會顯示預設內容。
* 點擊「自動生成多國語言」，AI 會把預設內容翻譯到還沒有內容的語言，已經寫好的語言不會被覆蓋。要先有預設內容才能使用。
* 點擊「清除生成的翻譯」會清空各語言的內容，預設內容不受影響。
* 在「支援語言」視窗點擊「儲存」後，還要回到「Agent 文件」視窗點擊「儲存」才會生效。

> 注意：同時翻譯五種語言的執行時間較長屬於正常現象。

#### 版本

<figure><img src="../.gitbook/assets/image (113).png" alt=""><figcaption></figcaption></figure>

每次儲存 Readme 都會留下一個版本，內容沒有變更時不會新增。點擊編輯器右上方的「版本」按鈕可以：

* 查看各版本的內容，也可以切換語言，查看該版本各語言的內容。
* 選擇舊版本後點擊「還原」，該版本（含所有語言）會存成新版本並立即生效。
* 刪除不需要的舊版本。目前的版本不能還原，也不能刪除。

### 撰寫維護文件

維護文件是寫給維護這個 Agent 的人看的，例如記下為什麼要加某個知識庫、還有哪些問題沒解決。換人接手時，打開維護文件就能了解來龍去脈。

<figure><img src="../.gitbook/assets/a4-maintenance-doc.jpg" alt=""><figcaption></figcaption></figure>

1. 開啟「Agent 文件」，切換到「維護文件」分頁。
2. 在各標題下撰寫內容，或用下方的 AI 輸入列請 AI 產生。
3. 點擊「儲存」。

* 還沒有內容時，編輯器會預填「用途」「架構」「設計決策」「TODO」「已知問題」五個標題，可以照著填，也可以自己增加章節。
* 最多 20000 個字元。維護文件只有一種語言，沒有「支援語言」按鈕。
* 還沒儲存的修改會暫存在這台電腦的瀏覽器中，下次開啟時會詢問「偵測到未儲存的維護文件變更，是否要還原？」。
* 刪除 Agent 時，維護文件會一起刪除。

#### 用 AI 產生或更新維護文件

維護文件分頁下方的 AI 輸入列，會依編輯器目前的內容決定 AI 要做什麼：

| 情況             | 輸入列怎麼填                          | AI 會做什麼                                                          |
| -------------- | ------------------------------- | ---------------------------------------------------------------- |
| 還沒有內容（只有預填的標題） | 可以補充提示，也可以不填直接送出                | 依這個 Agent 目前的設定寫出五段內容；設定看不出來的地方會寫「待補」，不會自己編造                     |
| 已有內容，輸入列留空     | 留空直接送出                          | 依目前的設定只更新「用途」與「架構」，其他章節維持原樣。新加入的知識庫或工具，會在「設計決策」最後加一條「待補」，提醒你補上原因 |
| 已有內容，有填說明      | 例如「把已知問題改成英文」                   | 依說明改寫整份維護文件                                                      |
| 先在編輯器選取一段文字    | 描述想怎麼改，也可以不填直接送出（不填時 AI 會潤飾這一段） | 只改寫選取的部分                                                         |

* AI 的結果不會自動儲存，不滿意可以用編輯器工具列的 ↶ 復原。
* AI 寫完後，編輯器下方會提醒「請確認內容未包含機密資訊，並補上標示為「待補」的項目。」。
* AI 撰寫中無法切換分頁、儲存或關閉視窗。

#### 維護文件的版本

每次儲存維護文件都會留下一個版本，內容沒有變更時不會新增。在維護文件分頁點擊「版本」按鈕，可以查看各版本、刪除舊版本，或選擇舊版本後點擊「還原」。

* 還原會把該版本存成新版本，只影響維護文件，不會動到 Readme。
* 維護文件有還沒儲存的修改時，還原前會先提醒「還原會捨棄維護文件未儲存的修改。」。
* 目前的版本不能還原，也不能刪除。

### 使用者查看 Agent 卡片 <a href="#shi-yong-zhe-cha-kan-agent-ka-pian" id="shi-yong-zhe-cha-kan-agent-ka-pian"></a>

Agent 卡片是 Agent 的說明卡，所有 Agent 都有，不需要另外設定。使用者可以從兩個地方打開：

* **工作空間的 Agent**：將滑鼠移到 Agent 上，點擊 ⓘ 按鈕。ⓘ、分享、加入我的最愛這三個按鈕，只有滑鼠移到該 Agent 上時才會出現。
* **對話畫面右上方**：點擊 ⓘ 按鈕。還沒開始對話、只看到問候畫面時也找得到。

<figure><img src="../.gitbook/assets/agent-card.jpg" alt=""><figcaption></figcaption></figure>

卡片分成規格（上圖 1、2）與 README（上圖 3）兩區：

| 區塊     | 內容                                                                   |
| ------ | -------------------------------------------------------------------- |
| 規格     | 系統讀取 Agent 目前的設定自動產生，不能編輯，設定改了就會跟著更新。標題旁標示「依 Agent 設定自動產生」           |
| README | Agent 編輯者撰寫的 Readme，依使用者的介面語言顯示，沒有該語言的內容時顯示預設內容。還沒有撰寫時顯示「還沒有 README」 |

規格包含以下欄位：

| 欄位          | 說明                                                                                          |
| ----------- | ------------------------------------------------------------------------------------------- |
| 圖示、名稱、類型、描述 | Agent 的基本資訊                                                                                 |
| 擁有者         | Agent 目前的擁有者                                                                                |
| 管理者         | 權限中角色為 Agent 管理員的成員；沒有時顯示「-」                                                                |
| 最後更新時間      | Agent 設定最後一次儲存的時間                                                                           |
| 可上傳檔案       | 對應對話面板的「檔案處理」開關，顯示「是」或「否」                                                                   |
| 回覆格式        | 對應對話面板的「豐富內容」開關，顯示「豐富內容」或「一般文字」                                                             |
| 資源          | 這個 Agent 用到的技能、MCP 伺服器、MCP 工具、內建工具、知識庫與 SubAgents。預設收成一行並顯示總數，點開會列出各類別與數量，再點類別可以看到每一項的名稱與描述 |

* 資源只列出已加入而且啟用的項目，沒有項目的類別不顯示。開啟 Canvas、GenBI 或「用預設工具解析 Excel」時，會列在內建工具；「協作」中加入外部 Agent 時，會列出「A2A 委派」並寫出外部 Agent 的名稱。
* 只有 Agent 使用權限的人，只會看到自己有權限的資源，數量也只計算看得到的項目；一項都沒有時顯示「沒有可顯示的資源」。有編輯權限的人會看到全部。
* 資源名稱與描述會依介面語言顯示；技能與 MCP 伺服器沒有多國語言設定，一律顯示原文。
* 某一類資源暫時讀不到時，該類會顯示「暫時無法載入，請稍後再試」與「重試」，「資源」那一行會改顯示「部分無法載入」，其他內容照常顯示。
* Claw Agent、Agent Connect 與工作流程 Agent 的卡片，規格只顯示圖示、名稱、類型與描述。
* 卡片上沒有「開始對話」按鈕。要開始對話，請直接點擊工作空間的 Agent。

### 匯出、匯入與複製 <a href="#hui-chu-hui-ru-yu-fu-zhi" id="hui-chu-hui-ru-yu-fu-zhi"></a>

匯出單一 Agent 檔案（`.proas`）、批次匯出或用「套件匯入」搬移時，會一併帶上 Readme 與維護文件目前的版本（Readme 含所有語言），舊版本不會帶上。匯入這個檔案或複製 Agent 時，它們會成為新 Agent 的第一個版本。

* 維護文件只有在匯出或複製的人有這個 Agent 的編輯權限時才會帶上；沒有編輯權限時照常匯出或複製，只是不含維護文件。
* 匯出檔中的維護文件超過 20000 個字元時，Agent 仍會匯入成功，但維護文件不會還原，匯入結果會附上英文提示，請重新撰寫。

## 權限

清單權限說明請參照 [模組權限角色介紹- Agent 清單權限](../ru-men-zhi-nan/quan-xian-gong-neng-jie-shao.md#agent-qing-dan)。

權限設定說明請參照 [權限操作功能介紹- Root 權限](../ru-men-zhi-nan/quan-xian-cao-zuo-gong-neng-jie-shao.md#root-quan-xian)。

要查看這個 Agent 的設定被誰在什麼時候修改，請參照 [活動](activity.md)。

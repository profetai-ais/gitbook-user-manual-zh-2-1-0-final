---
description: 點擊知識庫頁面中的知識卡片即可進入設定頁面。
---

# 管理知識

## **數據集**

**數據集**設定頁面允許使用者上傳及管理檔案，AI Studio 支援的檔案類型為：

* 長篇文字內容（如 TXT、Markdown、DOCX、HTML、JSONL，非純圖片的 PDF 等）
* 結構化資料（CSV、Excel 等）

<figure><img src="../.gitbook/assets/image (21).png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="80">項目</th><th width="180">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>編輯表格</td><td>允許使用者編輯表格的呈現方式</td></tr><tr><td>2</td><td>刷新</td><td>點擊後重新整理表格</td></tr><tr><td>3</td><td>篩選</td><td>可依據欄位篩選內容</td></tr><tr><td>4</td><td>我的清單</td><td>開啟後，會只顯示你創建的資料</td></tr><tr><td>5</td><td>批次下載</td><td>可一次勾選多個項目批次下載</td></tr><tr><td>6</td><td>刪除</td><td>勾選列表中的數據集後將顯示刪除按鈕，點擊後將刪除已勾選的數據集</td></tr><tr><td>7</td><td>搜尋</td><td>使用者可輸入關鍵字篩選</td></tr><tr><td>8</td><td>新增/匯入</td><td>上傳檔案，或建立一個空白的數據集</td></tr><tr><td>9</td><td>操作</td><td>將滑鼠移到列上會出現操作按鈕，可查看「日誌」（處理紀錄，詳見<a href="guan-li-zhi-shi.md#cha-kan-chu-li-ji-lu-ri-zhi">查看處理紀錄（日誌）</a>），或編輯、刪除對應的數據集。數據集被鎖定時（例如知識重建中），只剩「日誌」可以使用</td></tr></tbody></table>

## **新增數據集**

### 手動新增

<figure><img src="../.gitbook/assets/09a_guan-li-zhi-shi_add-dataset-menu.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/09b_guan-li-zhi-shi_create-dataset-form.png" alt=""><figcaption></figcaption></figure>

1. 點選知識庫選單中的「數據集」項目
2. 點擊畫面靠右上方的「新增」按鈕，選擇「數據集」
3. 填寫「名稱」
4. 視需要填寫「描述」（選填）
   *   **留空**

       數據集加入內容後，系統會依內容自動產生描述。描述由排程處理，可能需要一段時間才會出現。
   *   **自行填寫**

       使用你填寫的描述。之後數據集內容異動時，系統不會自動改掉這段描述。

之後要更新描述時，在數據集清單編輯該數據集，點擊「描述」旁的「重新生成」。確認「重新生成會覆蓋目前的描述（包含手動填寫的描述），確定要繼續嗎？」後，系統會依目前的內容重新產生描述。

### 匯入檔案

<figure><img src="../.gitbook/assets/image (36).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (26).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (29).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (30).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (31).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (32).png" alt=""><figcaption></figcaption></figure>

1. 點擊「知識設定選單」中的 _數據集_ 項目
2. 點擊「新增/匯入」按鈕後選擇 _匯入檔案_
3. 點擊「上傳區域」開啟系統視窗，選擇要上傳的檔案，完成後按 _下一頁_
4. 選擇處理模式：自動處理與手動處理。若選擇自動處理，將會直接到步驟 6；若選擇手動處理，將會到步驟 5
5. 資料處理部分可在左側「檔案處理」選項中選擇將檔案內容切分的策略，點擊 _產生分段結果_ 後將在右側顯示切分後的資料預覽，確認處理方式後按 _下一頁_
6. 再次確認內容後點擊「上傳」按鈕上傳檔案
7. 頁面返回數據集列表，待檔案狀態欄呈現「完成」後資料即可被使用

#### 匯入圖檔

<figure><img src="../.gitbook/assets/kb-import-image-file.jpg" alt=""><figcaption></figcaption></figure>

圖檔（例如 JPG、PNG）不能用手動處理設定切分方式，系統會自動用預設模型產生描述。選擇手動處理後，在步驟 5 選到圖檔時：

* 左側的設定會停用（圖中 1）。
* 檔案選單中，圖檔旁會顯示「圖檔將自動以預設模型產生描述」（圖中 2）。

同一批的其他檔案仍可以照常設定。

### 檔案上傳限制

為確保資料處理效能與索引品質，數據集匯入檔案時有以下限制：

| 項目           | 限制                                                    |
| ------------ | ----------------------------------------------------- |
| 單次匯入檔案數量上限   | 最多 **100** 個檔案                                        |
| 一次選取的檔案總大小上限 | **300 MB**                                            |
| 單一檔案大小上限     | 由系統管理員在 **系統設定 → 配置 → 知識庫** 的「知識庫上傳限制」設定，上傳畫面會顯示目前的上限 |

補充說明：

* 若超過上述任一限制，系統會顯示提示訊息並阻止上傳，請減少檔案數量、分批上傳，或拆分檔案後再重新匯入。
* 若檔案為大型文件（例如長篇 PDF / DOCX），建議先移除不必要的圖片或附錄內容，以避免處理時間過長。

#### 預覽與下載存取控管

來源文件的預覽與下載權限分開控制。能查看來源文件或預覽內容，不代表可以下載原始檔案。

* 具備下載權限的使用者：可依畫面提供的操作按鈕，從數據集清單、資料塊檢視或來源入口下載原始檔案。
* 僅具備預覽權限或沒有下載權限的使用者：可依介面提供的功能預覽來源內容，但無法透過來源入口取得原始檔案；下載入口可能不顯示或無法操作。

若需開放他人下載數據集檔案，請由管理員至「數據集存取權限」為指定數據集新增可存取的組織或使用者，並儲存設定，操作方式請參照[權限操作功能介紹－Object 存取權限](../ru-men-zhi-nan/quan-xian-cao-zuo-gong-neng-jie-shao.md#cun-qu-quan-xian)。

#### 疑難排解：權限設定顯示異常

若在「數據集存取權限」頁面出現權限細節未顯示、區塊空白或展開無內容，請依序嘗試：

1. 點擊 重新整理 重新載入列表，或切換到其他選單再切回。
2. 確認已在左側 數據集 區域選取到目標檔案/數據集。
3. 確認目前帳號具備「AI Studio 管理員／AI Studio 領域使用者／知識庫清單管理員／知識管理員／知識編輯者」等可管理該知識的權限；若無，請聯繫管理員協助。

### 支援的數據集格式

數據集支援上傳多種檔案格式，您可依資料類型選擇適合的檔案進行匯入。

<table><thead><tr><th width="195">資料類型</th><th>支援格式</th></tr></thead><tbody><tr><td><strong>文字檔</strong></td><td><code>.txt</code>、<code>.md</code>、<code>.csv</code>、<code>.json</code>、<code>.html</code>、<code>.htm</code>、<code>.yaml</code>、<code>.yml</code>、<code>.xml</code>、<code>.log</code>、<code>.text</code></td></tr><tr><td><strong>文件檔</strong></td><td><code>.pdf</code>、<code>.doc</code>、<code>.docx</code>、<code>.ppt</code>、<code>.pptx</code>、<code>.xls</code>、<code>.xlsx</code>、<code>.xlsm</code>、<code>.xltx</code>、<code>.xltm</code></td></tr><tr><td><strong>圖片</strong></td><td><code>.jpg</code>、<code>.jpeg</code>、<code>.png</code>、<code>.gif</code>、<code>.bmp</code>、<code>.webp</code></td></tr><tr><td><strong>音訊</strong></td><td><code>.m4a</code>、<code>.mp3</code>、<code>.wav</code>、<code>.webm</code>、<code>.ogg</code>、<code>.aac</code>、<code>.flac</code></td></tr><tr><td><strong>影片</strong></td><td><code>.mp4</code>、<code>.mov</code>、<code>.avi</code>、<code>.mkv</code>、<code>.3gp</code></td></tr><tr><td><strong>壓縮檔</strong></td><td><code>.zip</code>、<code>.tar</code>、<code>.gz</code>、<code>.tgz</code>、<code>.7z</code></td></tr></tbody></table>

> **注意**
>
> * 實際可以上傳的副檔名，由系統管理員在 **系統設定 → 配置 → 知識庫** 的「知識庫上傳限制」設定。升級前就儲存過上傳限制的環境，`.json`、`.yaml`、`.yml`、`.xml`、`.log`、`.text`、`.xlsm`、`.xltx`、`.xltm` 需要管理員在設定頁勾選後才能上傳。
> * 上述文字檔請使用 UTF-8 編碼。
> * 建議上傳可讀取且內容完整的檔案，以獲得較佳的知識擷取效果。
> * 若上傳壓縮檔，系統將自動解壓縮並匯入其中支援的檔案格式；不支援的檔案將會略過。
> * 若檔案受密碼保護、已損毀或格式異常，可能無法成功匯入。

### 數據集狀態資訊顯示

數據集清單的「狀態」欄會顯示每個數據集目前的處理狀態。點擊狀態圖示，會開啟該數據集最近一次的處理紀錄，並直接顯示「步驟跟蹤」，可以看到檔案處理到哪一步、哪一步失敗。處理紀錄的完整說明請參照[查看處理紀錄（日誌）](guan-li-zhi-shi.md#cha-kan-chu-li-ji-lu-ri-zhi)。

<figure><img src="../.gitbook/assets/dataset-status-icon.png" alt=""><figcaption></figcaption></figure>

#### 處理逾時

單一檔案在解析與切塊時，處理超過約 15 分鐘仍未完成，系統會視為逾時並停止處理；處理停在同一個步驟過久（數小時）時，也一樣會停止。這時數據集的狀態會顯示紅色叉叉的「錯誤」：

* 將滑鼠移到該列，點擊「日誌」可以查看錯誤訊息，詳見[查看處理紀錄（日誌）](guan-li-zhi-shi.md#cha-kan-chu-li-ji-lu-ri-zhi)。
* 該列最右側會出現重試按鈕，點擊即可重新處理。

> 注意：大型文件（例如長篇 PDF／DOCX）比較容易處理逾時，建議先拆成較小的檔案，或移除不必要的圖片與附錄後再上傳。

## 查看處理紀錄（日誌） <a href="#cha-kan-chu-li-ji-lu-ri-zhi" id="cha-kan-chu-li-ji-lu-ri-zhi"></a>

檔案上傳後，系統會依序轉檔、解析、切塊、寫入知識庫、建立搜尋索引並產生描述。處理紀錄會記下每一次處理的每個步驟，以及花了多少時間、Token 與費用。例如上傳的 PDF 一直沒有完成，可以打開處理紀錄，看是卡在「轉成 PDF」還是「解析與切塊」，以及失敗的原因。

<figure><img src="../.gitbook/assets/dataset-logs-dialog.png" alt=""><figcaption></figcaption></figure>

1. 在數據集清單中，將滑鼠移到要查看的數據集上，點擊「日誌」；或直接點擊該列的狀態圖示。
2. 開啟「查看（數據集名稱）的日誌」視窗。從「日誌」開啟時預設顯示「詳情」，從狀態圖示開啟時直接顯示「步驟跟蹤」。
3. 同一個數據集處理過不只一次時（例如重建過），可以從視窗上方的「切換處理紀錄」選單選擇要看哪一次。選單會顯示每一次的狀態，以及處理類型（建立／重建）、執行者與區塊數。

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>日誌</td><td>開啟處理紀錄。每一列都有，數據集被鎖定時也可以查看</td></tr><tr><td>2</td><td>切換處理紀錄</td><td>處理過不只一次時才會出現，選擇要查看哪一次</td></tr><tr><td>3</td><td>詳情</td><td>這次處理的總覽，見下方說明</td></tr><tr><td>4</td><td>步驟跟蹤</td><td>每個處理步驟的狀態與用量，見下方說明</td></tr><tr><td>5</td><td>健診</td><td>解析與索引的檢查結果，見下方說明</td></tr></tbody></table>

### 詳情

上方顯示這次處理的「狀態」（處理中、已完成、失敗或等待重試）、「處理耗時」與「費用」；下方的「Metadata」列出區塊、Token 數、檔案數（成功／失敗）、執行者、嵌入模型、處理方式、處理類型、開始時間、結束時間與錯誤訊息。

> 注意：費用或 Token 數還不完整時會顯示「-」，避免把偏低的數字當成實際花費。

### 步驟跟蹤

依順序列出這次處理的每個步驟：「轉成 PDF」、「轉成圖片」、「解析與切塊」、「寫入知識庫」、「建立搜尋索引」、「產生描述」（依檔案類型，不一定每一步都有）。每一步會顯示狀態圖示、一句結果摘要（例如「切出 120 個區塊」）與耗時等用量，點擊可展開查看 Token 數、費用、嘗試次數與錯誤訊息等細節。

處理還沒成功時，步驟清單上方會顯示目前的情況：

| 顯示                             | 說明                                     |
| ------------------------------ | -------------------------------------- |
| 處理中：已完成 n 步，每 10 秒自動更新         | 還在處理，畫面會自動更新，不需要重新整理                   |
| 等待重試：「步驟名稱」暫時失敗，系統會自動再試，不用手動處理 | 這一步暫時失敗，系統會自動重試，步驟上會標示「第 n 次失敗，等待自動重試」 |
| 失敗：停在「步驟名稱」                    | 處理在這一步失敗。展開該步驟可查看錯誤訊息                  |

**重試這一步**：失敗的「轉成 PDF」或「轉成圖片」步驟右側會出現「重試這一步」。

1. 點擊「重試這一步」。
2. 在確認視窗中確認「要重試「步驟名稱」步驟嗎？只會重跑這一步。」。
3. 畫面顯示「已開始重試」後，系統會從這一步重新處理。

> 注意：
>
> * 只會重跑這一步，不會整份重新處理。
> * 「解析與切塊」等其他步驟失敗時不會出現「重試這一步」。
> * 顯示「這個步驟目前不能重試」時，代表狀態已經改變，畫面會自動更新。
> * 「解析與切塊」與「建立搜尋索引」有健診結果時，展開後可點擊「到健診看完整診斷」切到「健診」。

### 健診

列出這次處理的檢查結果，方便判斷搜尋品質不好的原因：

| 項目       | 內容              |
| -------- | --------------- |
| 解析結果     | 總頁數、成功頁數、失敗頁碼   |
| Chunk 品質 | 空白、過短、過長的區塊數    |
| 索引       | 成功、失敗的數量，以及失敗原因 |
| 檢索品質     | 目前顯示「指標定義中」     |

沒有發現問題時顯示「未發現問題」；沒有檢查資料時顯示「無診斷資料」。

> 注意：
>
> * 剛上傳、處理紀錄還沒建立時，視窗會顯示「處理紀錄建立中，畫面會自動更新」，稍等即可。
> * 顯示「載入處理紀錄失敗」時，請關閉視窗後再開一次。

## **新增數據集時的數據處理**

檔案上傳後的數據處理支援以下兩種形式：

* **直接分段**：套用使用者選項進行分段
* **QA 分段**：針對 Q\&A 內容的文件，以問題來分段

#### **直接分段**

當原始內容無明確問答結構，或使用者希望快速建立資料分段時，可啟用「直接分段」模式。系統將根據設定自動切分段落。

<table><thead><tr><th width="180">處理方式</th><th>說明</th></tr></thead><tbody><tr><td>自動</td><td>系統預設根據輸入內容長度與語言結構自動分段，適合快速上手、無需自訂規則的情境。當未指定切分方式時，系統會以斷行、句號等常見符號進行初步分段。</td></tr><tr><td>Token 分段</td><td>依據設定的分段 token 長度切分文本。建議單段長度控制在 100–1000 tokens 範圍內，避免語意破碎或截斷上下文。</td></tr><tr><td>自訂規則</td><td>提供更細緻的控制，除了段落長度（建議 100–1000）與重疊範圍（如 100 tokens）的設定外，還增加分隔符選項控制分段。</td></tr><tr><td>Regex 分段</td><td>透過特定字元（如 <code>\\n</code>、<code>。</code>、<code>,</code>、<code>;</code>）切分文本；可多種符號組合使用，適合一般自然語言處理場景。</td></tr></tbody></table>

<table><thead><tr><th width="180">處理方式的選項</th><th width="200">適用的分段處理方式</th><th>說明</th></tr></thead><tbody><tr><td>理想長度分段</td><td>Token 分段、自訂規則</td><td>可設定每個段落的目標長度（以 token 為單位）；數值越小分段越細，但上下文連結可能減弱；數值越大，則需搭配重疊範圍以保語境一致。</td></tr><tr><td>重疊範圍</td><td>Token 分段、自訂規則</td><td>定義每段與前一段重複的 token 數量（如 100），提升語境延續性。建議值介於 1 到理想長度 - 1 之間；適合處理多輪對話、技術文件等高語境需求內容。</td></tr><tr><td>自訂分隔符</td><td>自訂規則</td><td>設定辨識分段點的符號，以分號區隔。例：設定 <code>;; ;'';</code> 會在文中出現 <code>;</code>、<code>(空格)</code>、<code>''</code> 時產生分段。</td></tr><tr><td>規則</td><td>Regex 分段</td><td>使用者自訂分段的 Regex 語法，可點擊下方預設的分段範例進行編輯：<code>.+\\n?</code>（換行分段）、<code>[^。]+。?</code>（中文句號分段）。</td></tr><tr><td>移除最後的換行符</td><td>Regex 分段</td><td>是否自動移除段尾空行 <code>\\n$</code> 符號。</td></tr></tbody></table>

> 建議：使用 Token 分段 + 重疊範圍 可有效保持語意與上下文完整，避免語句從中被切斷造成資訊破碎遺失

#### **QA 分段**

在處理問答型文件內容（如 FAQ、客服紀錄、訪談稿等）時，可透過 QA 分段設定提升結構辨識度與語意清晰度。系統提供以下參數協助識別並切分問題與回答區塊。

<table><thead><tr><th width="200">選項</th><th>說明</th></tr></thead><tbody><tr><td>問題前綴</td><td>指定問題開頭的識別字串（如 <code>Q:</code>、<code>問題：</code>），系統將以此標記為新問題段落的起始點。</td></tr><tr><td>回答前綴</td><td>指定回答開頭的識別字串（如 <code>A:</code>、<code>回答：</code>），用來標記與問題對應的解答內容。</td></tr><tr><td>移除前綴</td><td>啟用後將自動移除問題與回答段落開頭的標記字串（如 <code>Q:</code>、<code>A:</code>）。</td></tr><tr><td>前綴表達式</td><td>支援使用正則表達式（Regex）進行問題與回答前綴的識別，適用於格式不固定或大量資料轉換的場景。例如：<code>^Q[0-9]*:</code> 可匹配多個問題編號。</td></tr><tr><td>移除最後一個換行符</td><td>啟用後將自動清除每段 QA 區塊結尾的多餘換行符。</td></tr></tbody></table>

## Excel 與 CSV 檔案的解析方式 <a href="#excel-dang-an-de-jie-xi-fang-shi" id="excel-dang-an-de-jie-xi-fang-shi"></a>

上傳到數據集的 Excel 或 CSV 檔案（`.xls`、`.xlsx`、`.xlsm`、`.xltx`、`.xltm`、`.csv`），系統會同時處理成兩種形式，Agent 再依問題的類型選擇用哪一種回答：

| 處理成   | 適合回答的問題     | 問題範例               |
| ----- | ----------- | ------------------ |
| 文字資料塊 | 找內容、看說明、做摘要 | 「這份報表列了哪些退貨原因？」    |
| 表格資料  | 需要計算數字的問題   | 「今年第一季東區的營收總和是多少？」 |

文字資料塊和其他文件一樣，依上方「新增數據集時的數據處理」的設定切分；表格資料則由系統從檔案中辨識出表格，專門用來計算。

> 注意：`.xlsm`、`.xltm` 裡的巨集不會載入，也不會執行，系統只讀取儲存格的內容。

### 系統如何讀取表格 <a href="#xi-tong-ru-he-du-qu-biao-ge" id="xi-tong-ru-he-du-qu-biao-ge"></a>

* Excel 檔會逐一讀取每個工作表，CSV 檔則當成一張表讀取。系統會找出表格的範圍與表頭，表頭不在第一列、有多層表頭或合併儲存格時，也會盡量辨識。
* 判斷每一欄是日期、數字或文字，並從表頭或表格上方的標示讀出單位與倍率，例如「單位：仟元」。
* Excel 中有公式的儲存格，讀取最後一次存檔時算出的結果。
* 計算時自動排除完全重複的列、小計列與無法分析的列；空白的儲存格不會自動補值。
* 同一份檔案中，欄位與單位相同的表格會合併成一張表計算；單位不同的表格不會合併。

### Agent 如何回答數字問題 <a href="#agent-ru-he-hui-da-shu-zi-wen-ti" id="agent-ru-he-hui-da-shu-zi-wen-ti"></a>

Agent 綁定這個知識庫後，遇到需要計算的問題，系統會直接對整張表計算，再由 Agent 說明結果，而不是讓 Agent 從搜尋到的片段自行加總，因此不會因為只搜到部分資料而漏算。

可以計算的類型：

* 加總、筆數、不重複筆數、平均、最大值、最小值
* 依欄位分組、加上篩選條件、排序、取前幾名
* 跨期比較，例如月增、年增
* 找出數值明顯偏高或偏低的項目

問題同時需要數字和原因時，例如「哪個廠區的良率下降最多？可能的原因是什麼？」，系統會先算出數字，再從文字資料塊找相關說明。

{% hint style="info" %}
判斷問題是否需要計算時使用的模型，由系統管理員在 **系統設定 → 配置 → 工作區 → 結構化查詢路由器** 設定，請參照[配置](../xi-tong-she-ding-zhi-nan/pei-zhi.md)。
{% endhint %}

### 整理 Excel 與 CSV 的建議 <a href="#zheng-li-excel-de-jian-yi" id="zheng-li-excel-de-jian-yi"></a>

為了讓系統讀對表格，上傳前可以先檢查：

* 單位寫在表頭或表格上方，例如「營收（仟元）」或「單位：元」。沒有標示幣別的「元」不會被當成新台幣。
* Excel 的日期請使用日期格式，不要存成文字；CSV 的日期請統一用同一種寫法，例如 2026-04-01。
* 欄位非常多的表格（超過 150 欄），後面的欄位可能不會被拿來計算，建議拆成幾張表。

> 注意：
>
> * 一個問題只會在一個數據集裡計算，無法把不同數據集的表格合併計算。
> * 系統的解析方式更新後，已上傳的檔案不會自動重新解析；要套用新的解析結果，請重新上傳檔案。
> * 若表格無法辨識，Agent 仍可以用文字資料塊回答找內容的問題，但數字問題可能無法精準計算。

## **檢視/編輯數據集**

點擊檔案列表中的檔案名稱將開啟 _資料塊_ 檢視頁面，允許使用者閱覽被索引的資料內容，並可按需編輯。

<figure><img src="../.gitbook/assets/image (38).png" alt=""><figcaption></figcaption></figure>

<table><thead><tr><th width="80">項目</th><th width="180">選項</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>返回</td><td>點擊後返回數據集首頁</td></tr><tr><td>2</td><td>編輯</td><td>點擊後顯示資料塊的 <em>編輯</em> 與 <em>刪除</em> 操作選項</td></tr><tr><td>3</td><td>搜尋欄</td><td>允許使用者輸入文字搜尋相關的資料塊</td></tr><tr><td>4</td><td>新增/匯入</td><td>點擊後可手動新增資料塊</td></tr><tr><td>5</td><td>參考檔案</td><td>顯示與資料塊關聯的所有檔案，包括被用作切分的原始檔案與作為參考資料的檔案</td></tr></tbody></table>

## **編輯資料塊內容**

使用者可優化資料塊內容，以提升 LLM 生成回覆時引用資料的正確性，例如為 Q\&A 類型的資料塊增加可能的問題表達方式。

<figure><img src="../.gitbook/assets/image (39).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (40).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (41).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (42).png" alt=""><figcaption></figcaption></figure>

1. 點擊資料塊的「編輯」按鈕後選擇 _編輯_
2. 點擊彈出視窗右上方的「編輯」按鈕開啟編輯介面欄位
3. 點擊 _問題_ 標題右側的「+」按鈕新增問題
4. 輸入問題內容後點擊介面右上方的「✔️」按鈕儲存變更

## **建立參考檔案**

AI Studio 在引用數據集內容生成回覆時，可以新增相關檔案作為參考來源，例如提供 PDF 或 PPT 的特定頁面及圖片等。

<figure><img src="../.gitbook/assets/image (43).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (44).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (45).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (46).png" alt=""><figcaption></figcaption></figure>

1. 點擊右上角的「參考檔案」
2. 點擊「+」按鈕開啟系統視窗
3. 選擇要上傳的檔案，完成後按 _確認_
4. 完成附加參考檔案的建立

## **Testing**

建立數據集後，使用者可使用 Testing 功能進行提問，查看生成回覆時引用了哪些資料塊的內容，並可透過調整檢索參數對搜尋結果進行評分，從而優化資料內容以提升引用資料的準確性。

<figure><img src="../.gitbook/assets/image (19).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (49).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (51).png" alt=""><figcaption></figcaption></figure>

1. 點擊「知識庫」中的「Testing」項目
2. 點擊「齒輪」按鈕，開啟檢索參數設定
3. 在「重新排序模型」選單選擇要使用的模型
4. 點擊「確認」按鈕儲存參數設定
5. 在「檢索文字」中輸入要查詢的內容／問題後按 _查詢_ 按鈕送出
6. 搜尋結果將列於「召回結果」中，並依照召回分數高低排序
7. 點擊任一 _召回結果_ 可查看完整資訊內容，並可點擊「索引」標籤頁查看系統用於檢索該資料塊的索引

> 注意：Testing 分頁設定的檢索參數會暫時保留。離開頁面（例如切換到列表頁）後再進入同一個知識的 Testing 分頁，會帶入上一次設定的參數；這些參數僅供測試，不會影響 Agent 的設定。

### 召回與重新排序

<figure><img src="../.gitbook/assets/image (52).png" alt=""><figcaption></figcaption></figure>

知識檢索的運作分為兩個階段，先進行「召回」，再進行「重新排序」，以兼顧檢索的完整度與準確度。

* **召回（Retrieval）**：第一階段中，系統依語意相似度，從知識庫中找出一批與問題可能相關的內容。此階段著重涵蓋範圍，盡量不遺漏可能有用的資料。
* **重新排序（Rerank）**：第二階段中，以 LLM 模型逐一評估上一階段所找出的每則內容與問題的相關程度，重新排列其先後順序，並僅保留最相關的內容作為回覆依據。

| 階段            | 目的    | 說明                                |
| ------------- | ----- | --------------------------------- |
| 召回（Retrieval） | 提升完整度 | 依語意相似度（向量檢索），從知識庫中廣泛找出可能相關的內容     |
| 重新排序（Rerank）  | 提升準確度 | 由 LLM 模型評估各內容的相關程度並重新排序，保留最相關資料片段 |

> 備註：召回著重檢索的完整度，重新排序著重結果的準確度。兩者分工，若缺少重新排序，檢索結果的準確度可能下降。

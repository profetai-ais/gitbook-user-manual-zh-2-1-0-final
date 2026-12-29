# 標籤

## 簡介

標籤功能可協助使用者透過標籤分類與管理系統中的項目。使用者可為每個項目加上不同標籤，方便在清單中快速辨識、篩選與查找目標項目。使用者可在此集中查看、建立、編輯、停用或刪除標籤，用群組整理標籤，並確認每個標籤所屬的功能模組。

<figure><img src="../.gitbook/assets/v210-tag-list-2.jpg" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>篩選</td><td>依狀態、群組、名稱、建立者或修改日期縮小清單範圍</td></tr><tr><td>2</td><td>群組管理</td><td>建立、重新命名或刪除群組，請參閱<a href="biao-qian-guan-li.md#yong-qun-zu-zheng-li-biao-qian">用群組整理標籤</a></td></tr><tr><td>3</td><td>狀態</td><td>標籤目前是「啟用」或「停用」，請參閱<a href="biao-qian-guan-li.md#qi-yong-yu-ting-yong-biao-qian">啟用與停用標籤</a></td></tr><tr><td>4</td><td>群組</td><td>標籤所屬的群組，沒有歸類的標籤顯示「無」</td></tr></tbody></table>

## 建立標籤

<figure><img src="../.gitbook/assets/image (746).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (747).png" alt=""><figcaption></figcaption></figure>

1. 進入「系統設定」中的「標籤」頁面
2. 選擇要添加標籤的模組
3. 點選右上角「建立」按鈕
4. 輸入標籤名稱，亦可點擊右側按鈕建立多語言標籤，請參閱[ 多國語言設定](biao-qian-guan-li.md#duo-guo-yu-yan-she-ding)
5. 需要時選擇「群組」。「啟用」預設為開啟
6. 確認內容無誤後，點選儲存或建立。建立完成後，標籤會出現在清單中

### 多國語言設定

<figure><img src="../.gitbook/assets/image (748).png" alt=""><figcaption></figcaption></figure>

1. 點擊畫面的「地球」按鈕進行自動翻譯，使用者也可以手動編輯內容
2. 自動翻譯完成後點擊「確定」按鈕，儲存內容

> 注意：「模型」選單中的大語言模型選項請依實際安裝環境的配置為主，說明文件內呈現的選項僅供參考。

### 注意事項

* 標籤主要用於分類、篩選與管理項目。建議使用者建立標籤前先確認命名規則，避免同一模組中出現意義相近但名稱不同的標籤，造成後續管理不易。
* 同一個功能模組下不可建立重複名稱的標籤；不同功能模組下可使用相同名稱的標籤。例如 Agent 與 知識庫未來可分別擁有相同名稱的標籤，但兩者會隸屬於不同功能模組。
* 標籤名稱支援多語系，搜尋時會依照目前系統語系進行查詢。若使用者切換語系，顯示或搜尋結果可能會依語系設定有所不同。

## 啟用與停用標籤 <a href="#qi-yong-yu-ting-yong-biao-qian" id="qi-yong-yu-ting-yong-biao-qian"></a>

不想再讓大家使用某個標籤，但又想保留已經貼上的紀錄時，可以停用標籤，不需要刪除。

<figure><img src="../.gitbook/assets/v210-tag-edit-2.jpg" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>群組</td><td>選擇標籤要歸到哪個群組，不歸類時選擇「無」</td></tr><tr><td>2</td><td>啟用</td><td>關閉後，這個標籤不會出現在選擇標籤與標籤篩選的清單裡；已貼上的資源不受影響</td></tr></tbody></table>

1. 將滑鼠移到要停用的標籤，點擊該列右側的「編輯」。
2. 關閉「啟用」，點擊「儲存」。
3. 系統會顯示「停用標籤」確認視窗，列出正在使用這個標籤的資源。確認後，點擊「停用」。

要恢復使用時，重新開啟「啟用」並儲存即可。

停用後：

* 已經貼上的標籤會照常顯示，但不能再貼到其他資源上。
* 複製、匯入資源時，會略過已停用的標籤，不會貼到新的資源上。

> 注意：
>
> * 確認視窗最多列出 50 個資源，其餘會顯示「還有 N 個資源未列出」。系統查不到使用數時，會顯示「無法取得使用數」，仍然可以停用。
> * 停用模型類型的系統標籤後，新建立的模型不會自動貼上這個標籤，設定頁的選模型下拉選單會找不到這些新模型。
> * 系統標籤只有 Portal 管理員可以編輯與停用。

## 用群組整理標籤 <a href="#yong-qun-zu-zheng-li-biao-qian" id="yong-qun-zu-zheng-li-biao-qian"></a>

標籤數量很多時，可以把標籤歸到不同群組，例如把部門名稱的標籤放在「部門」群組，再用篩選只看這一組。群組只用來整理「標籤」頁，不影響標籤能不能被選用。每個模組的群組各自獨立。

<figure><img src="../.gitbook/assets/v210-tag-group-dialog-2.jpg" alt=""><figcaption></figcaption></figure>

1. 選擇模組後，點擊清單上方的「群組管理」。
2. 在「名稱」輸入群組名稱，點擊「建立」。
3. 點擊「關閉」回到標籤清單。
4. 將滑鼠移到要歸類的標籤，點擊該列右側的「編輯」，在「群組」選擇剛才建立的群組，再點擊「儲存」。

建立後的群組會列在「群組管理」視窗中，並顯示群組裡有幾個標籤。點擊群組右側的「重新命名」可修改名稱，點擊「刪除」可刪除群組。

> 注意：刪除群組後，裡面的標籤會移回「無」，標籤本身與已貼上的資源不受影響。

## 刪除標籤

當使用者刪除已被其他資料使用的標籤時，系統會顯示刪除確認視窗，並提供兩種處理方式：

* **替換其他標籤**

若選擇「替換其他標籤」，使用者需指定一個新的標籤作為替換目標。確認後，所有原本引用此標籤的資料都會改為引用新的標籤。此動作完成後無法復原。

* **不替換，刪除所有關聯**

若選擇「不替換，刪除所有關聯」，系統會移除所有資料與此標籤的關聯。原資料本身不會被刪除，但資料上將不再保留此標籤。此動作完成後無法復原。

<figure><img src="../.gitbook/assets/image (751).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (752).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (753).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (754).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (755).png" alt=""><figcaption></figcaption></figure>

1. 進入「標籤」頁面。
2. 找到欲刪除的標籤，點選該列右側的刪除圖示。
3. 選擇處理方式：
   * 選擇「替換其他標籤」，並指定要替換成的新標籤。
   * 或選擇「不替換，刪除所有關聯」。
4. 點選「繼續」。
5. 系統會根據你的選擇再次顯示確認視窗，確認內容無誤後，點選「替換」或「刪除」完成操作。

### 注意事項

* 刪除標籤或替換標籤關聯後，動作無法復原。執行前請先確認該標籤是否仍被其他資料使用，並確認是否需要先替換成其他標籤。
* 若選擇「替換其他標籤」，所有引用原標籤的資料都會改為引用新標籤。若選擇「不替換，刪除所有關聯」，所有引用原標籤的資料都會移除該標籤關聯。
* 替換的目標不能是已停用的標籤。
* 刪除標籤只會移除標籤本身或其關聯，不會刪除已套用該標籤的功能模組或其他資料。

# 標籤

## 簡介

標籤功能可協助使用者透過標籤分類與管理系統中的項目。使用者可為每個項目加上不同標籤，方便在清單中快速辨識、篩選與查找目標項目。使用者可在此集中查看、建立、編輯或刪除標籤，並確認每個標籤所屬的功能模組。

<figure><img src="../.gitbook/assets/image (745).png" alt=""><figcaption></figcaption></figure>

## 建立標籤

<figure><img src="../.gitbook/assets/image (746).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (747).png" alt=""><figcaption></figcaption></figure>

1. 進入「系統設定」中的「標籤」頁面
2. 選擇要添加標籤的模組
3. 點選右上角「新增」按鈕
4. 輸入標籤名稱，亦可點擊右側按鈕建立多語言標籤，請參閱[ 多國語言設定](biao-qian-guan-li.md#duo-guo-yu-yan-she-ding)
5. 確認內容無誤後，點選儲存或建立。建立完成後，標籤會出現在清單中

### 多國語言設定

<figure><img src="../.gitbook/assets/image (748).png" alt=""><figcaption></figcaption></figure>

1. 點擊畫面的「地球」按鈕進行自動翻譯，使用者也可以手動編輯內容
2. 自動翻譯完成後點擊「確定」按鈕，儲存內容

> 注意：「模型」選單中的大語言模型選項請依實際安裝環境的配置為主，說明文件內呈現的選項僅供參考。

### 注意事項

* 標籤主要用於分類、篩選與管理項目。建議使用者建立標籤前先確認命名規則，避免同一模組中出現意義相近但名稱不同的標籤，造成後續管理不易。
* 同一個功能模組下不可建立重複名稱的標籤；不同功能模組下可使用相同名稱的標籤。例如 Agent 與 知識庫未來可分別擁有相同名稱的標籤，但兩者會隸屬於不同功能模組。
* 標籤名稱支援多語系，搜尋時會依照目前系統語系進行查詢。若使用者切換語系，顯示或搜尋結果可能會依語系設定有所不同。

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
* 刪除標籤只會移除標籤本身或其關聯，不會刪除已套用該標籤的功能模組或其他資料。

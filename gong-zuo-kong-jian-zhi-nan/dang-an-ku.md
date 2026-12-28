---
description: 檔案庫把 AI 在你的對話中產生的檔案，以及你從 Canvas 加入的內容集中在一個地方，方便查找、預覽、下載，或帶到新的對話繼續使用。
---

# 檔案庫

## 檔案庫是什麼

Agent 在對話中產生的報告、試算表、圖片等檔案，原本要先找到當時的對話才拿得到。檔案庫會把這些檔案列在同一頁，不用再一則一則對話翻找。

例如上週請 Agent 做了一份出貨異常報表，這週想請另一個 Agent 依這份報表寫簡報大綱，就可以在檔案庫勾選這份報表，直接帶到新的對話中使用。

檔案庫會列出：

* AI 在你自己的對話中產生、而且已處理完成的檔案。
* 排程在你自己的對話中產生的檔案。
* 你從 Canvas 加入的文件、程式碼與流程圖，做法詳見[對話空間 - 加入檔案庫](ai-studio-gong-zuo-kong-jian-1.md#jia-ru-dang-an-ku)。

下列檔案不會出現在檔案庫：

* 你自己上傳的檔案，以及知識庫、數據集的檔案。
* 別人分享給你的對話中的檔案。
* 分享對話或 Canvas 時，系統另外產生的檔案。
* 處理中、失敗、已取消或已過期的檔案。
* 已刪除的對話中的檔案。

## 開啟檔案庫

<figure><img src="../.gitbook/assets/file-library-list.jpg" alt=""><figcaption></figcaption></figure>

在工作空間左側清單點擊「探索」下方的 **檔案庫**，即可開啟。檔案由新到舊排列。

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>檔案庫</td><td>開啟檔案庫，右側的數字是檔案數量</td></tr><tr><td>2</td><td>格狀檢視／清單檢視</td><td>切換檔案的呈現方式，預設為清單檢視</td></tr><tr><td>3</td><td>勾選框</td><td>勾選要帶到新對話的檔案，勾選表頭可以全選這一頁</td></tr><tr><td>4</td><td>來源對話</td><td>產生這個檔案的對話，點擊會在新分頁開啟該對話</td></tr><tr><td>5</td><td>下載與「⋮」</td><td>將滑鼠移到檔案列上才會出現。「⋮」選單有「在新對話中使用」與「下載」；從 Canvas 加入的項目另有「從檔案庫移除」</td></tr><tr><td>6</td><td>分頁</td><td>切換頁數，以及每頁顯示的數量：12、24（預設）、48 或 96 個</td></tr></tbody></table>

格狀檢視會以卡片顯示縮圖、檔名與建立時間，適合用畫面找圖片或報告：

<figure><img src="../.gitbook/assets/file-library-grid.jpg" alt=""><figcaption></figcaption></figure>

* 圖片、PDF（第一頁）與 HTML（開頭畫面）會顯示縮圖；其他檔案、超過 20 MB 的 PDF、超過 2 MB 的 HTML，或縮圖載入失敗時，會顯示檔案類型圖示。
* 還沒有任何檔案時，會顯示「還沒有檔案」與「AI 在你的對話中產生的檔案，以及從 Canvas 加入的檔案會出現在這裡」。
* 顯示「載入失敗」時，點擊「重試」重新載入。

> 注意：音檔只能下載逐字稿。

## 搜尋與篩選檔案

<figure><img src="../.gitbook/assets/file-library-search-filter.jpg" alt=""><figcaption></figcaption></figure>

1. 在檔案庫上方的搜尋框輸入關鍵字，會比對檔名與來源對話的名稱，輸入後清單會跟著更新。
2. 要只看某一種檔案時，在右側的下拉選單選擇「圖片」「文件」「音檔」或「其他」；選擇「全部」會恢復顯示所有類型。

沒有符合的檔案時，會顯示「無符合結果」，點擊「清除篩選」即可回到完整清單。

## 預覽檔案

<figure><img src="../.gitbook/assets/file-library-preview.jpg" alt=""><figcaption></figcaption></figure>

沒有勾選任何檔案時，點擊檔案的卡片或整列，就會開啟預覽視窗。

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>檔案資訊</td><td>來源對話、建立時間與檔案大小</td></tr><tr><td>2</td><td>前往來源對話</td><td>開啟產生這個檔案的對話，可以查看當時的提問與回覆</td></tr><tr><td>3</td><td>下載</td><td>下載這個檔案</td></tr><tr><td>4</td><td>在新對話中使用</td><td>把這個檔案帶到新的對話，詳見下方<a href="dang-an-ku.md#zai-xin-dui-hua-zhong-shi-yong-dang-an">在新對話中使用檔案</a></td></tr></tbody></table>

可以預覽的檔案有圖片、PDF、文件（.md）、HTML、流程圖與程式碼。預覽只能查看，不能修改。

> 注意：
>
> * 文件、HTML、流程圖與程式碼超過 1 MB 時不提供預覽。
> * 其他格式會顯示「此檔案目前不提供預覽」，請下載後開啟。

## 移除或刪除檔案 <a href="#yi-chu-dang-an" id="yi-chu-dang-an"></a>

檔案的來源不同，做法也不同：

| 檔案來源        | 做法                                                                                                            |
| ----------- | ------------------------------------------------------------------------------------------------------------- |
| 從 Canvas 加入 | 將滑鼠移到檔案上，點擊「⋮」，選擇 **從檔案庫移除**，再於確認視窗確認                                                                         |
| AI 在對話中產生   | 檔案庫不能直接刪除，請到來源對話的「對話檔案」中刪除，詳見[對話空間 - 檔案狀態與預覽](ai-studio-gong-zuo-kong-jian-1.md#dang-an-zhuang-tai-yu-yu-lan) |

> 注意：從檔案庫移除後，來源對話的內容，以及已帶到新對話的檔案都不受影響。之後可以回到來源對話重新加入。

## 在新對話中使用檔案 <a href="#zai-xin-dui-hua-zhong-shi-yong-dang-an" id="zai-xin-dui-hua-zhong-shi-yong-dang-an"></a>

可以把一個或多個檔案帶到新的對話，交給任何一個可以上傳檔案的 Agent 繼續處理，不需要先下載再上傳。

### 選擇檔案

<figure><img src="../.gitbook/assets/file-library-selected.jpg" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>勾選檔案</td><td>勾選要使用的檔案。格狀檢視時，將滑鼠移到卡片上才會出現勾選框</td></tr><tr><td>2</td><td>在新對話中使用</td><td>勾選後才會出現，點擊後選擇要接收檔案的 Agent</td></tr><tr><td>3</td><td>已選 N 個</td><td>目前勾選的數量，點擊「×」會清除所有勾選</td></tr></tbody></table>

> 注意：已經勾選檔案時，點擊其他檔案會變成勾選或取消勾選，不會開啟預覽。切換頁數或檢視方式，勾選的檔案都會保留。

### 選擇 Agent 並開始對話

<figure><img src="../.gitbook/assets/file-library-select-agent.jpg" alt=""><figcaption></figcaption></figure>

1. 點擊「在新對話中使用」，開啟「選擇 Agent」視窗。
2. 選擇要接收檔案的 Agent。視窗會先列出「最近使用」的 5 個 Agent，下方是「全部 Agent」，也可以用搜尋欄查找。
3. 點擊「開始對話」。系統會開啟新對話，並把檔案放進輸入框，不會自動送出。
4. 確認檔案、輸入要求後送出。不需要的檔案可以在送出前個別移除。

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>已選 N 個檔案</td><td>這次要帶到新對話的檔案</td></tr><tr><td>2</td><td>搜尋 Agent</td><td>輸入名稱查找 Agent</td></tr><tr><td>3</td><td>Agent</td><td>點擊選擇。沒有開放上傳檔案的 Agent 無法選擇，會顯示「這個 Agent 未開放上傳檔案，無法選擇」</td></tr><tr><td>4</td><td>開始對話</td><td>用選擇的 Agent 開啟新對話</td></tr></tbody></table>

開啟新對話後，檔案會以附件的方式放在輸入框中：

<figure><img src="../.gitbook/assets/file-library-attached.jpg" alt=""><figcaption></figcaption></figure>

送出後，同一個對話中可以繼續追問這些檔案，不用再帶入一次。

> 注意：
>
> * 帶入的檔案也會列在新對話的「對話檔案」中，來源對話不受影響。
> * 送出時若檔案已經失效（例如來源檔案被刪除），訊息不會送出，並提示「檔案「檔名」已無法使用，請移除後再送出」。輸入的文字會保留，移除失效的檔案後再送出即可。
> * 送出後，如果來源對話被刪除或檔案過期，新對話的「對話檔案」會把該檔案標示為「已失效」，Agent 也無法再讀取。

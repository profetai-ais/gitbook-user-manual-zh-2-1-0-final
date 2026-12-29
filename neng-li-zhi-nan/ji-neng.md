# 技能

## 簡介

透過新增不同的 Skill，Agent 可以執行更多特定任務，例如取得外部資訊、串接工具、處理特定流程，或完成原本無法直接執行的操作。你可以依照需求為 Agent 配置合適的 Skill，讓它在回應與執行任務時更靈活，也更貼近實際使用情境。

<figure><img src="../.gitbook/assets/skill_list_v1.16.png" alt=""><figcaption></figcaption></figure>

## 手動新增技能

<figure><img src="../.gitbook/assets/skill_add_menu_v1.16.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/skill_create_dialog_v1.16.png" alt=""><figcaption></figcaption></figure>

1. 到 Capability → Skill 技能分頁
2. 點擊右上角 Add（新增），選擇「Skill」
3. 選擇分類的群組（Category），亦可點擊右邊 + 號新增群組
4. 左側為清單目錄（File Explorer），第一次新建技能時預設有一個不能刪除的 SKILL.md，但可再另外新增資料夾以及檔案，新增的方式可參考[新增資料夾或檔案](ji-neng.md#xin-zeng-zi-liao-jia-dang-an)
5. 依照格式填入檔案內容
6. 點擊 Create（建立）

### 匯入檔案

點擊左側清單上方的匯入檔案按鈕，並選擇要匯入的類型，分別有 Import files（匯入檔案）及 Import directory（匯入目錄）。

<figure><img src="../.gitbook/assets/skill_import_files_menu_v1.16.png" alt=""><figcaption></figcaption></figure>

### 新增資料夾 / 檔案 <a href="#xin-zeng-zi-liao-jia-dang-an" id="xin-zeng-zi-liao-jia-dang-an"></a>

點擊左側清單上方的按鈕，可選擇新增檔案或資料夾，根據選擇的類型輸入名稱。

<figure><img src="../.gitbook/assets/skill_new_file_v1.16.png" alt=""><figcaption></figcaption></figure>

> 注意：新增檔案時需要另外新增副檔名，例如： readme.md。

### 編輯 / 刪除資料夾或檔案

將滑鼠懸停在準備編輯或刪除的資料上，右側會出現功能按鈕，使用者能根據需求做點擊使用

<figure><img src="../.gitbook/assets/skill_file_edit_delete_v1.16.png" alt=""><figcaption></figcaption></figure>

### 未儲存的修改會自動暫存

在技能編輯頁修改內容時，還沒儲存的修改會暫存在這台電腦的瀏覽器中。點擊 X 或「取消」會直接關閉，不會再跳出確認視窗。

1. 下次開啟同一個技能時，會出現「有未儲存的變更」視窗，詢問「偵測到上次未儲存的變更，是否復原？」。
2. 選擇復原，上次的修改會放回編輯器，確認內容後再儲存。
3. 選擇不復原，會顯示已儲存的版本並清掉暫存，之後不再詢問。

> 注意：
>
> * 暫存只存在目前使用的瀏覽器，換電腦或清除瀏覽器資料後就沒有了。
> * 儲存成功後暫存會自動清除，再開啟時不會詢問。
> * 若暫存之後有其他人儲存了新版本，開啟時會直接顯示最新版本，不會詢問復原，避免蓋掉對方的內容。

## 預選工具

在技能的 Markdown 檔（例如 SKILL.md）中，可以直接指定這個技能要用到的工具。Agent 加入這個技能時，這些工具會一起加入，不需要再到 Agent 的工具設定逐一勾選。例如「每週業績報表」技能預選了查詢銷售資料庫的 MCP 工具，Agent 只要加入這個技能就能使用該工具。

<figure><img src="../.gitbook/assets/skill-editor-slash-tools.png" alt=""><figcaption></figcaption></figure>

1. 在技能編輯頁，或 Skill Builder 的草稿面板，開啟一個 Markdown 檔。
2. 在要提到工具的位置輸入「/」，會跳出工具清單（依群組排列）。繼續輸入文字可以依工具名稱或描述篩選。
3. 選擇工具，工具會以標籤顯示在內容中。
4. 要指定工具的預設參數時，點擊標籤上的齒輪，在參數視窗設定後確認。
5. 儲存技能。

* 清單只會列出已啟用、而且你有使用權限的工具。
* 工具已被刪除或你沒有權限時，點擊齒輪會提示「找不到這個工具或您沒有權限，只能直接編輯 JSON。」，只能直接編輯參數的 JSON。

### Agent 加入有預選工具的技能

* Agent 的工具清單會出現這些工具，並標示「由 技能名稱 加入」；多個技能預選了同一個工具時，顯示「由 技能名稱 等 N 個技能加入」。
* 這些工具不能單獨移除，滑鼠移到上面會提示「要移除這個工具，請移除加入它的技能。」。
* 工作流程的 LLM 節點加入這個技能時，執行時也會自動帶上這些工具。
* 加入技能時，若已加入的其他技能對同一個工具的同一個參數設定了不同的值，會跳出「選擇要保留的參數值」視窗。請逐項選擇要保留哪一個技能的值，再點擊「儲存」；選好的值會成為這個 Agent 上該工具的預設參數。

> 注意：工具被技能預選時，MCP 頁面無法刪除這個工具，詳見[MCP - 停用、刪除或修改前的提醒](mcp.md#ting-yong-shan-chu-huo-xiu-gai-qian-de-ti-xing)。

## 匯入技能

<figure><img src="../.gitbook/assets/skill_from_device_menu_v1.16.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/skill_import_dialog_v1.16.png" alt=""><figcaption></figcaption></figure>

1. 到 Capability → Skill 技能分頁
2. 點擊右上角 Add（新增），選擇「From Device」
3. 將檔案拖曳到上傳區，或點擊 Choose File 選擇檔案（僅支援 **.zip, .md, .skill**），可以一次加入多個檔案
4. 替每個檔案選擇分類的群組，亦可點擊右上角「+ Category」新增群組
5. 點擊 Import（匯入），完成建立

> 注意：
>
> * 技能包壓縮後超過管理員設定的「技能包總大小上限」時，會顯示「技能包壓縮後超過允許的大小。請將大型資料檔移出技能包」，技能不會建立。可以把大型資料檔移出技能包再匯入，或請管理員調高上限，詳見[配置 - 技能包上傳限制](../xi-tong-she-ding-zhi-nan/pei-zhi.md#ji-neng-bao-shang-chuan-xian-zhi)。
> * 在技能編輯頁或 Skill Builder 新增、修改檔案後超過上限時，也無法儲存，原本的技能內容不變。
> * 整包超過 50 MB 的技能無法在 Skill Builder 中修改。

### 格式不符時用 AI 修正 <a href="#ge-shi-bu-fu-shi-yong-ai-xiu-zheng" id="ge-shi-bu-fu-shi-yong-ai-xiu-zheng"></a>

匯入的 SKILL.md 不符合[命名規範](ji-neng.md#skill.md-ming-ming-gui-fan)時，會跳出「修正 Skill 格式」視窗，指出問題在第幾行、違反哪一條規則，例如「名稱只能使用小寫英文字母、數字與連字號。」。不需要自己改檔案再重新上傳，可以直接請 AI 修正。

<figure><img src="../.gitbook/assets/skill-import-fix.jpg" alt=""><figcaption></figcaption></figure>

1. 查看視窗列出的問題與所在的行數（上圖 1）。
2. 點擊「AI 修正」，畫面會並列「修正前」與「修正後」的內容（上圖 3）。
3. 不滿意時，點擊「重新生成」（上圖 2，修正過一次後「AI 修正」會變成這個按鈕）；確認沒問題後點擊「匯入」（上圖 4）。

> 注意：顯示「這個檔案有無法自動修正的問題，請修改檔案後重新上傳。」時，AI 無法處理，請自行修改檔案後再匯入一次。

### 已經有同名的技能 <a href="#yi-jing-you-tong-ming-de-ji-neng" id="yi-jing-you-tong-ming-de-ji-neng"></a>

匯入的技能和現有技能同名時，會跳出視窗詢問處理方式。一次匯入多個檔案時，可以全部用同一種方式，也可以逐一選擇：

| 處理方式 | 結果                                             | 適合情況        |
| ---- | ---------------------------------------------- | ----------- |
| 替換   | 替現有的技能建立新版本，使用它的 Agent 不需要重新設定。安全掃描通過前，技能會暫時停用 | 更新同一個技能     |
| 重新命名 | 另外建立一個新技能，原本的 Agent 仍使用舊的                      | 內容不同，只是剛好同名 |

同名的技能屬於其他使用者時，只能重新命名。

### 掃描提示「沙盒缺少 Python 套件」 <a href="#sha-he-que-shao-python-tao-jian" id="sha-he-que-shao-python-tao-jian"></a>

技能裡的程式用到沙盒沒有安裝的 Python 套件時，掃描結果會顯示「沙盒缺少 Python 套件」，列出缺少的套件與使用它的檔案。技能仍然可以匯入，但執行到這些程式時可能失敗。沙盒的套件不能在畫面上新增，請改寫程式，只用沙盒已有的套件。可以用的套件清單詳見[配置 - 沙盒 Python 套件](../xi-tong-she-ding-zhi-nan/pei-zhi.md#sha-he-python-tao-jian)。

### 掃描時的其他提醒

安全掃描也會檢查技能能不能順利執行，有問題時會列在掃描結果：

| 提醒      | 代表什麼                           | 怎麼處理              |
| ------- | ------------------------------ | ----------------- |
| 缺少引用的檔案 | 技能的文件提到某個檔案，但技能裡沒有             | 把檔案加進技能，或修改提到它的文件 |
| 工具無法使用  | 技能引用的工具不存在、已停用，或 MCP 伺服器已移除此工具 | 重新啟用工具，或改用其他工具    |
| 執行環境不相容 | 技能需要的版本和沙盒不同，或沙盒沒有需要的程式        | 改寫技能，或請系統管理員協助    |

這些提醒不影響安全等級，技能仍然可以匯入和使用，但執行到有問題的部分時可能失敗。

## 從 SkillsMP 匯入技能

### 啟用 SkillsMP 匯入選項

<figure><img src="../.gitbook/assets/image (407).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/key_management_v1.16.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/key_management_skillsmp_v1.16.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/skill_import_skillsmp_option_v1.16.png" alt=""><figcaption></figcaption></figure>

若要在 AIS 中顯示 SkillsMP 匯入選項，請先完成以下設定：

1. 前往 SkillsMP 官方平台申請個人或企業帳號，建立一組 API 金鑰（API Key）
   * 申請網址：[https://skillsmp.com/docs/api](https://skillsmp.com/docs/api)
2. 回到 AIS，進入：System Setting → Key Management（系統設定 → 金鑰），詳見 [金鑰](../xi-tong-she-ding-zhi-nan/mi-yue-guan-li.md)
3. 點選右上角 Create（新增）
4. 在 Type（類型）欄位選擇：SkillsMP
5. 將從 SkillsMP 取得的 API 金鑰貼入 API Key 欄位，點擊 Ok
6. 完成新增後，技能頁的 Add 選單才會顯示「From SkillsMP」選項

> 注意：SkillsMP 匯入功能需先完成 API 金鑰設定後才會顯示。若未在「金鑰」頁面中新增 SkillsMP 類型的 API 金鑰，系統將不會顯示 SkillsMP 匯入選項。

#### 使用限制

SkillsMP API 會依據是否使用 API 金鑰，套用不同的請求限制：

1. 未使用 API 金鑰
   * 每日最多可發送 50 次請求
   * 每分鐘最多可發送 10 次請求
   * 僅支援 關鍵字搜尋
2. 已使用 API 金鑰
   * 每日最多可發送 500 次請求
   * 每分鐘最多可發送 30 次請求
   * 支援 關鍵字搜尋
3. 不支援萬用字元搜尋
   * SkillsMP API 不支援使用萬用字元進行搜尋，例如：\*
4. Quota 用量追蹤
   * 每一次 API 回應都會包含相關的 response headers，可用於追蹤目前的 quota 使用狀況

### 在 AIS 內使用 SkillsMP 匯入技能

<figure><img src="../.gitbook/assets/skill_skillsmp_entry_v1.16.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/skill_skillsmp_dialog_v1.16.png" alt=""><figcaption></figcaption></figure>

1. 到 Capability → Skill 技能分頁
2. 點擊右上角 Add（新增），選擇「From SkillsMP」
3. 在 Category 選擇群組
4. 將滑鼠移到要匯入的技能上，點擊該列右側的「+」按鈕，也可以先用右上角的搜尋框輸入關鍵字找到技能

點擊「+」後，技能會排進匯入佇列在背景匯入，不需要等待：

* 可以連續點擊多個技能的「+」依序匯入，也可以直接關閉視窗。改選 Category 只會影響之後點擊的技能。
* 排隊中的技能，該列會顯示虛線圓圈；匯入中則顯示轉圈。
* 技能清單最上方會列出你排隊中、匯入中與匯入失敗的項目。排隊中與失敗的項目可以點擊「×」移除；匯入中的項目無法移除。
* 匯入完成時，畫面會顯示「技能 名稱 匯入成功」；失敗時會連同原因一起顯示，例如「技能 名稱 匯入失敗：找不到 SKILL.md」。
* 每個人排隊中加上匯入中的技能最多 10 個，超過時會顯示「匯入佇列已滿，請等目前的匯入完成」。整個系統同時最多匯入 2 個技能，其餘依序排隊。
* 單一技能匯入超過 15 分鐘會視為逾時，該列顯示「匯入逾時，請稍後重新匯入」。

名稱和現有的技能重複時，會跳出改名視窗，並預先填好建議的名稱（例如「原名稱-1」）。修改「名稱」欄位後點擊「匯入」；名稱格式不符或仍然重複時，錯誤會顯示在欄位下方。

![](../.gitbook/assets/skillsmp-import-correct.jpg)

匯入失敗的項目，會在技能清單該列的最右側顯示原因：

| 顯示的原因                      | 處理方式                                                                                                                |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| 名稱已被使用，請移除後重新匯入            | 移除這一列，再重新匯入並改用其他名稱                                                                                                  |
| 匯入逾時，請稍後重新匯入               | 移除這一列，稍後再匯入一次                                                                                                       |
| 無法從來源下載技能                  | SkillsMP 暫時無法下載，請稍後再試                                                                                               |
| 找不到 SKILL.md               | 這個技能缺少必要的 SKILL.md，無法匯入                                                                                             |
| 找到多個 SKILL.md              | 一個技能只能有一個 SKILL.md，這個技能無法匯入                                                                                         |
| SKILL.md 開頭的設定區塊格式錯誤       | 這個技能的 SKILL.md 開頭寫法有誤，無法匯入                                                                                          |
| 缺少描述（description）          | 這個技能沒有寫描述，無法匯入                                                                                                      |
| 描述超過 1024 字                | 這個技能的描述太長，無法匯入                                                                                                      |
| 描述不可包含 XML 標籤              | 這個技能的描述含有不允許的標籤，無法匯入                                                                                                |
| 技能包壓縮後超過允許的大小。請將大型資料檔移出技能包 | 先把大型資料檔移出技能包再匯入，或請管理員調高上限，詳見[配置 - 技能包上傳限制](../xi-tong-she-ding-zhi-nan/pei-zhi.md#ji-neng-bao-shang-chuan-xian-zhi) |
| 技能內容格式不符                   | 這個技能的內容不符合 AI Studio 的技能格式，無法匯入                                                                                     |
| 沒有建立技能的權限                  | 請洽管理員開啟技能的建立權限                                                                                                      |
| Category 已不存在              | 選用的群組已被刪除，請改選其他群組後重新匯入                                                                                              |
| 匯入中斷，請移除後重新匯入              | 移除這一列，再重新匯入                                                                                                         |
| 匯入失敗                       | 移除這一列後再匯入一次；一直失敗時請洽系統管理員                                                                                            |

因為技能內容而無法匯入時，可以先從 SkillsMP 下載技能檔案，修改後再用「從裝置」匯入。

## 搜尋技能

<figure><img src="../.gitbook/assets/image (78).png" alt=""><figcaption></figcaption></figure>

技能清單的搜尋欄除了可以輸入技能名稱，也可以輸入群組（Category）名稱，搜尋結果會顯示技能所屬的群組，方便辨識同名的技能。

### 依來源篩選

技能清單的「來源」欄顯示每個技能是怎麼來的，也可以在篩選面板選擇「來源」，只列出某一種來源的技能。

![技能來源欄](../.gitbook/assets/03a-skill-source-column.jpg)

![技能來源篩選](../.gitbook/assets/03b-skill-source-filter.jpg)

| 來源       | 說明                                     |
| -------- | -------------------------------------- |
| 手動上傳     | 手動新增，或從裝置匯入的技能                         |
| Git      | 從 Git 儲存庫匯入的技能                         |
| 系統       | 系統內建的技能                                |
| SkillsMP | 從 SkillsMP 匯入的技能                       |
| Agent 記憶 | 由 Agent 記憶轉換而成的技能                      |
| Agent 產生 | 由 ProfetAI Skill Builder 等 Agent 產生的技能 |

沒有來源資料的舊技能會顯示「-」。

> 注意：系統內建的技能是全站共用的，只有平台管理員看得到、能修改或刪除；其他管理員在技能清單看不到這些技能，但 Agent 仍然可以照常使用。

## 批次調整分類

<figure><img src="../.gitbook/assets/image (83).png" alt=""><figcaption></figcaption></figure>

在技能清單勾選多個技能後，可一次變更它們的分類群組，不需要逐一編輯。

## 批次刪除技能

<figure><img src="../.gitbook/assets/image (84).png" alt=""><figcaption></figcaption></figure>

勾選多個技能後，可使用清單左上角的刪除按鈕一次刪除。若其中有技能正被 Agent 使用，系統會先列出受影響的 Agent，確認後才會刪除，詳見下方「停用、刪除或修改前的提醒」。

## 匯出技能

<figure><img src="../.gitbook/assets/skill-row-more-export.png" alt=""><figcaption></figcaption></figure>

將滑鼠移到技能清單的任一列，點擊右側的「⋮」，選擇「匯出」，即可下載這個技能的 ZIP 檔。

* 匯出的是技能的完整原始檔，只有技能管理員、技能編輯者，或有下載權限的人看得到「匯出」。只有使用權限的人無法匯出。
* 為了保護技能內容，Agent 在對話中如果逐字貼出技能檔案的大段原文，該段會被換成「〔Skill 原文不在對話中提供〕」。需要技能檔案時，請由有權限的人從技能清單匯出。

## 查看 Bundle <a href="#cha-kan-shi-yong-zhong-de-agent" id="cha-kan-shi-yong-zhong-de-agent"></a>

<figure><img src="../.gitbook/assets/v210-skill-bundle-2.jpg" alt=""><figcaption></figcaption></figure>

Bundle 會列出這個技能被哪些地方使用，以及技能本身用到哪些項目。修改或刪除前先查看，就知道會影響哪些地方。

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>被使用、使用</td><td>「被使用」列出用到這個技能的項目，例如 Agent；「使用」列出這個技能用到的項目，例如工具</td></tr><tr><td>2</td><td>名稱</td><td>點擊名稱會在新分頁開啟詳細頁面，Bundle 視窗會保留。工具沒有詳細頁面，無法點擊</td></tr><tr><td>3</td><td>類型</td><td>例如 Agent、工具。可用上方的類型篩選與搜尋縮小範圍</td></tr><tr><td>4</td><td>狀態</td><td>這個項目目前的狀態</td></tr><tr><td>5</td><td>建立者</td><td>建立這個項目的人</td></tr><tr><td>6</td><td>查看關聯</td><td>在同一個視窗改看該項目的關聯。點擊標題下方的路徑可回到上一層</td></tr></tbody></table>

1. 將滑鼠移到技能清單的任一列，點擊 **Bundle**。
2. 在 **被使用** 或 **使用** 分頁查看相關項目。
3. 需要繼續往下查時，點擊該列的 **查看關聯**。

> 注意：「Bundle」按鈕會依你對該技能的編輯或刪除權限顯示。

### 停用、刪除或修改前的提醒

<figure><img src="../.gitbook/assets/skill-affected-agents.png" alt=""><figcaption></figcaption></figure>

技能正被 Agent 使用時，進行下列動作前，系統會先列出「受影響的 Agent」，並提醒這個動作可能影響這些 Agent 的回應或相關任務的執行，確認後才會繼續：

| 動作            | 系統行為                |
| ------------- | ------------------- |
| 停用（單筆或批次）     | 列出受影響的 Agent，確認後才停用 |
| 刪除（單筆或批次）     | 列出受影響的 Agent，確認後才刪除 |
| 在技能編輯頁修改內容並儲存 | 列出受影響的 Agent，確認後才儲存 |
| 啟用            | 不會檢查，直接啟用           |

沒有 Agent 使用時，停用會直接完成，不會再跳出確認；刪除則顯示一般的刪除確認。若系統暫時查不到是否有 Agent 使用（例如連線逾時），停用前仍會提醒「可能有 Agent 使用」，確認後才停用。

技能被刪除後，系統會自動把它從所有 Agent 的設定與工作流程中移除，並通知這些 Agent 的擁有者，不需要先到各個 Agent 解除綁定。工作流程模板引用的這個技能也會一併移除，之後從模板建立的 Agent 不會帶著已刪除的技能。以下情況無法刪除：

* 技能正被已發布的 A2A Agent 使用。請先從該 A2A 移除這個技能並重新發布，或刪除該 A2A 發布，再刪除技能。批次刪除時，只要其中一個技能是這種情況，整批都不會刪除。
* 技能正被系統 Canvas 設定使用。

## **SKILL.md 命名規範**

**名稱：**

* 最多 64 個字元
* 只能包含小寫英文字母、數字與連字號
* 不可包含 XML 標籤
* 僅允許使用半形字元

**描述：**

* 不可留空
* 最多 1024 個字元
* 不可包含 XML 標籤
* 僅允許使用半形字元
* 應說明這個 Skill 的功能，以及適合在什麼情況下使用

## 檢視安全等級

每一筆技能匯入後，系統都會自動掃描一遍，並給予不同的安全等級分類，顯示在清單的「風險」欄位；也可以在篩選面板選擇「風險」，只列出某個等級的技能。點擊圖示會開啟「技能名稱 風險」視窗，查看每個問題的防護等級、檔案名稱、描述、修復建議與觸發規則。

<figure><img src="../.gitbook/assets/skill-list-risk-column.png" alt=""><figcaption></figcaption></figure>

### 疑似誤報

系統管理員在「系統設定 → 配置 → 能力」把「技能掃描設定」的「掃描引擎」設為「NVIDIA/SkillSpector（靜態規則）」，並選了「技能掃描判斷模型」時，掃描後會再逐條判斷每個問題是不是誤報。系統認為可能是誤報的問題，會在掃描結果中標示「疑似誤報」，將滑鼠移到標籤上可查看信心值。掃描引擎是「自訂（LLM 掃描）」時，不會出現這個標籤。

* 標示疑似誤報的問題仍會列在掃描結果中，不會被刪除。
* 中風險以下的疑似誤報，不會讓技能被停用；高風險以上的問題即使標示疑似誤報，技能仍會被停用。

### 用 AI 修復風險

技能被掃描出風險時，可以請 AI 依掃描結果修改檔案，不需要自己逐條對照修復建議。必須有這個技能的編輯權限才能使用。

<figure><img src="../.gitbook/assets/skill-ai-repair-dialog.jpg" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/skill-ai-repair-editor.jpg" alt=""><figcaption></figcaption></figure>

| 項目 | 名稱    | 說明                                        |
| -- | ----- | ----------------------------------------- |
| 1  | AI 修復 | 前往技能編輯頁，並開啟有風險的檔案                         |
| 2  | 檔案清單  | 有風險的檔案旁會顯示圓點，將滑鼠移上去可以查看風險等級。改過的檔案會標示「已改過」 |
| 3  | 輸入框   | 以淺色字顯示系統準備好的修復內容                          |
| 4  | ✨     | 送出修復內容，由 AI 改寫目前開啟的檔案                     |
| 5  | 復原、重做 | 對結果不滿意時，回到改寫前的內容                          |
| 6  | 儲存    | 儲存修改後的檔案，系統會重新掃描                          |

1. 在技能清單點擊「風險」欄位的圖示，開啟風險視窗。
2. 點擊右下角的 **AI 修復**。
3. 確認輸入框中的修復內容。想先調整時，按 Tab 鍵帶入輸入框再修改，這時還不會送出。
4. 點擊 ✨ 送出。
5. 查看改寫後的內容。還有其他檔案有風險時，在檔案清單點擊該檔案，重複上述步驟。
6. 點擊 **儲存**。

> 注意：
>
> * AI 一次只修改目前開啟的檔案，儲存前都不會生效。
> * 中風險以下的疑似誤報不會列入修復內容；高風險以上的疑似誤報仍會列入。技能已因掃描結果被停用時，所有風險都會列入。
> * 匯入技能時開啟的風險視窗沒有「AI 修復」，請在匯入後從技能清單開啟。

「AI 修復」不能點擊時，將滑鼠移到按鈕上可以看到原因：

| 原因               | 說明                    |
| ---------------- | --------------------- |
| 這些風險都是疑似誤報，不需要修復 | 可以直接使用這個技能            |
| 有風險的檔案都無法用 AI 改寫 | 有風險的都不是文字檔，請自行修改後重新匯入 |

### 安全等級判定

目前安全等級的判定是依據 **OWASP Top 10 for LLM** 相關規範進行檢查與評估。

參考資料：[https://genai.owasp.org/llm-top-10/](https://genai.owasp.org/llm-top-10/)

### 技能掃描規則

技能掃描規則用於設定技能掃描時使用的模型與檢查規則。此功能可協助系統在技能建立或匯入時，檢查技能內容是否符合平台規範，降低不安全設定、異常行為或不符合預期內容被使用的風險。

此功能預設為啟用狀態。若無特殊需求，建議保留系統預設設定。

> 若有設定的需求，**AI Studio 管理員**可依照以下路徑進入設定頁面：
>
> 系統設定 → 配置 → 技能掃描設定

### 技能啟用防護

<figure><img src="../.gitbook/assets/image (85).png" alt=""><figcaption></figcaption></figure>

若管理員在「系統設定 → 配置」啟用了技能啟用防護，被評為高風險的技能將無法啟用，其他安全等級的技能則可正常啟用。

### 無法使用的技能提示

<figure><img src="../.gitbook/assets/image (95).png" alt=""><figcaption></figcaption></figure>

只有實際被停用的技能，才會出現在技能風險提示視窗中，並顯示「此技能因被評為 {風險等級} 風險而無法使用」。

* 多個技能被停用時，會全部列在提示視窗中，各自顯示自己的風險等級。
* 被評為高風險、但仍為啟用狀態的技能，可以正常使用，不會出現在提示視窗中，也不會顯示風險提醒。
* 沒有任何技能被停用時，不會跳出提示視窗。

## AI 協助生成技能

技能可以用兩種方式請 AI 幫忙：

<table><thead><tr><th width="172"></th><th>用對話建立／修改技能</th><th>在技能編輯頁用 AI 改寫</th></tr></thead><tbody><tr><td>適合</td><td>從零建立一個技能，或大幅調整既有技能</td><td>微調既有技能的某個檔案或某段文字</td></tr><tr><td>在哪裡操作</td><td>工作空間對話＋右側草稿面板</td><td>技能編輯頁</td></tr><tr><td>AI 改動範圍</td><td>整個技能</td><td>目前開啟的那個檔案，或選取的那段文字</td></tr></tbody></table>

{% hint style="info" %}
只有管理員與領域使用者可以使用 ProfetAI Skill Builder。
{% endhint %}

### 從 Agent 對話建立或改善技能

<figure><img src="../.gitbook/assets/image (97).png" alt=""><figcaption></figcaption></figure>

當你與 Agent 的討論產生了值得重複使用的流程、做法或專業知識時，可以直接在原對話中呼叫 **@ProfetAI Skill Builder**。Skill Builder 會在背景把剛才的討論整理成新的技能，或改善既有的技能；這段期間你可以繼續和原本的 Agent 對話，不需要另開對話。

#### 操作方式

<figure><img src="../.gitbook/assets/d1-skill-builder-bg.jpg" alt=""><figcaption></figcaption></figure>

1. 在 Agent 對話的輸入框輸入「@」，選擇 **ProfetAI Skill Builder**，描述想做成什麼樣的技能後送出。
2. Skill Builder 會在背景執行，輸入框上方會出現「Builder 背景任務」工作列，顯示這個任務的狀態。工作列的說明請參照 [Agent Builder - 在其他對話中使用](../agent-zhi-nan/agent-builder.md#zai-qi-ta-dui-hua-zhong-shi-yong)。
3. Skill Builder 需要更多資訊時，原本的 Agent 會在對話中用選項卡轉問你，直接在卡片上回答即可。
4. Skill Builder 建立技能後，這段對話會出現草稿卡，並標示「來源：Skill Builder」。點擊草稿卡可在右側檢視與修改，操作方式與下方「用對話建立技能」相同。
5. 技能儲存後，原本的 Agent 會在對話中回覆結果。

在 Agent 對話裡做出來的技能，儲存並通過安全掃描後，會自動加進這個 Agent，Agent 原本的技能都會保留。加入的狀態如下：

| 狀態             | 說明                                                                 |
| -------------- | ------------------------------------------------------------------ |
| 等待安全掃描         | 技能還在安全掃描，掃描完成後才會加入                                                 |
| 已加入此 Agent     | 技能已經加進這個 Agent                                                     |
| 此 Agent 已有這個技能 | 這個 Agent 原本就有這個技能，例如改善的是它已經在用的技能，不會重複加入                            |
| 未加入此 Agent     | 沒有加入，例如技能因安全掃描結果被停用、技能尚未啟用、你沒有這個 Agent 的編輯權限，或這個 Agent 是工作流程 Agent |

技能加入後，或因上述原因沒有加入時，會收到系統通知；沒有加入時，通知會說明原因和接下來怎麼做。掃描完成後的結果請看系統通知。

* 要取消時，點擊工作列上該任務的取消（停止）按鈕；在對話中按停止，會同時取消這段對話所有的背景任務。
* Skill Builder 在等你回答超過 24 小時，任務會逾時。
* 任務進行中想補充需求時，直接在對話中告訴原本的 Agent，它會把補充轉給 Skill Builder。
* 多人對話、Web App，以及 Agent Connect 與 Claw Agent 的對話不能使用 @ProfetAI Skill Builder。
* Agent 設定頁的調試預覽也可以 @ProfetAI Skill Builder，操作方式相同。點擊草稿卡打開右側編輯區時，左側的設定欄會自動收起。
* 直接開啟和 ProfetAI Skill Builder 的對話（下方「用對話建立技能」）不會在背景執行，操作方式不變。

{% hint style="info" %}
此功能適合將已經討論成熟、日後可能重複使用的知識或流程整理成技能。儲存前請先確認草稿內容。
{% endhint %}

### 用對話建立技能

#### 進入

<figure><img src="../.gitbook/assets/skill-add-with-agent.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/skill-builder-welcome.png" alt=""><figcaption></figcaption></figure>

1. 進入技能頁，點擊右上角「新增」。
2. 選擇「透過 Agent」，系統會把 ProfetAI Skill Builder 加入工作空間，並帶你進入對話。

> 只有管理員與領域使用者看得到「透過 Agent」。看不到時，請洽管理員確認你的帳號角色。

ProfetAI Skill Builder 歡迎頁面的快速提問，會依你目前的介面語言顯示。

#### 用對話描述需求

<figure><img src="../.gitbook/assets/skill-builder-draft-card.png" alt=""><figcaption></figcaption></figure>

1. 在輸入框用文字告訴 Agent 想要什麼技能，或想怎麼修改。Agent 可能會先整理技能的設計內容請你確認，確認後才開始建立。
2. 建立完成後，對話中會出現一張草稿卡，上面有技能名稱和版本號（例如「草稿 - 版本 1」）。之後每次修改都會產生新的草稿版本，同一份草稿只會顯示最新的那張卡。

> 提示：想把簡報、Word、Excel 或圖片放進技能當範本（例如讓技能套用公司的簡報版型），可以直接在這段對話上傳檔案，再請 Skill Builder 放進技能的 `templates/` 資料夾。它讀得到這段對話中最近上傳的 20 個檔案。圖片（png、jpg）不在技能安全掃描的範圍內。

#### 檢視與微調草稿

點擊草稿卡會打開右側的草稿面板，面板不會自動打開。

<figure><img src="../.gitbook/assets/skill-builder-draft-panel.png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">區域</th><th>功能</th></tr></thead><tbody><tr><td>1</td><td>版本選單</td><td>切換到其他草稿版本</td></tr><tr><td>2</td><td>檔案樹</td><td>新增、改名、刪除檔案</td></tr><tr><td>3</td><td>編輯器</td><td>直接修改檔案內容</td></tr><tr><td>4</td><td>右上按鈕</td><td>前往技能（儲存過之後才會出現）、下載 ZIP、關閉</td></tr><tr><td>5</td><td>分隔線</td><td>左右拖曳，調整對話區與草稿面板的寬度</td></tr></tbody></table>

{% hint style="info" %}
Agent 回覆期間，面板會顯示「ProfetAI Skill Builder 正在編輯 Skill…」並暫時鎖住，不能編輯。\
不會自動存檔。手動改過的內容要點擊「儲存」才會保存。
{% endhint %}

#### 儲存為正式技能

在版本選單選好要用的版本，點擊面板右下角的「儲存」。

第一次儲存時會出現「設定這個技能的權限」視窗。儲存後你就是這個技能的管理員，也可以在這裡一併分享給其他人；不分享也可以直接儲存，之後再到技能的成員管理調整。

<figure><img src="../.gitbook/assets/skill-builder-permissions.png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>搜尋對象</td><td>搜尋要分享的組織、公司、部門、角色或使用者</td></tr><tr><td>2</td><td>角色權限</td><td>選擇要給對方的技能角色</td></tr><tr><td>3</td><td>新增</td><td>把選好的對象加入分享清單</td></tr><tr><td>4</td><td>儲存</td><td>儲存為正式技能</td></tr></tbody></table>

儲存完成後：

<figure><img src="../.gitbook/assets/skill-builder-saved.png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>儲存提示</td><td>畫面上方會顯示「已保存至技能 {名稱}。」</td></tr><tr><td>2</td><td>前往技能</td><td>儲存後才會出現，點擊會另開分頁，帶你到該技能的頁面</td></tr></tbody></table>

* 儲存後面板不會關閉，可以繼續對話、繼續修改、再儲存一次。同一份草稿不管儲存幾次，都會存到同一個技能。
* 再次儲存時會出現「這個草稿已經儲存過」的提示，點擊「確認」後，會用目前選取的版本取代技能的內容。
* 草稿超過 14 天沒有修改，會整份刪除（含所有版本）；草稿所在的對話刪除後，草稿也會在下一次每日清理時刪除。已存進技能庫的技能不受影響，要保留的修改請記得儲存。保留天數由管理員在[配置 - Skill Builder 草稿保留期](../xi-tong-she-ding-zhi-nan/pei-zhi.md#skill-builder-cao-gao-bao-liu-qi)設定。

#### 有未存修改時

以下動作會先請你確認，避免修改遺失：

* 關閉面板（點擊 X 或「取消」）
* 切換到別的對話
* 點另一張草稿卡
* 送出新訊息：可以選「儲存後送出」或「直接發送」

{% hint style="warning" %}
直接關閉瀏覽器分頁不會提醒，未存的修改會遺失。
{% endhint %}

### 在技能編輯頁用 AI 改寫

#### 方式 A：改寫目前開啟的檔案

<figure><img src="../.gitbook/assets/image (767).png" alt=""><figcaption></figcaption></figure>

1. 在左側檔案樹點選一個文字檔，例如 SKILL.md 或 references/xxx.md。
2. 在編輯器底部的輸入框（顯示「Please help me rewrite it…」）寫下要怎麼改（例：「改得更精簡」「補上使用範例」），然後送出。檔案有內容時，輸入框也可以留空直接按 ✨，AI 會改寫整個檔案。
3. 等待期間編輯器會顯示「改寫中…」，這時不能編輯。完成後，AI 的修改會直接寫回編輯器。

重點：

1. AI 只會改你目前開啟的那一個檔案，不會動到其他檔案。
2. 如果沒有選檔案，或選到的是資料夾、圖片等非文字檔，輸入框會停用，並顯示「請先點擊一個檔案」。
3. 目前的檔案是空的、輸入框也是空的時，✨ 按鈕無法點擊，將滑鼠移到按鈕上會提示「請先輸入內容，或在輸入框描述要寫什麼」。
4. AI 認為不需要修改時，會顯示「AI 未提出任何變更」。

#### 方式 B：改寫選取的文字

<figure><img src="../.gitbook/assets/image (768).png" alt=""><figcaption></figcaption></figure>

1. 在編輯器中反白一段文字，旁邊會跳出「✨ 改寫」。
2. 輸入改寫要求並送出，AI 只會替換你反白的那一段。輸入框也可以留空直接送出，AI 會潤飾這一段（讓語意更清楚、修正錯字與文法，保持原意）。

#### 共通注意事項

* 改寫結果還沒存檔，要按頁面上的 儲存 才會保存。
* 對結果不滿意，可以用編輯器底部的 復原／重做 按鈕切換。
* 改寫失敗或逾時時，內容不會變更，畫面會顯示錯誤通知，輸入框裡的文字會保留，可以直接再送一次。
* 內容太長時會提示「內容太長，請圈選部分內容再改寫」，請改用方式 B 只改寫一段。
* 只有檢視權限的人，看不到 AI 改寫輸入框與「✨ 改寫」。
* 等待 AI 回覆期間如果內容被改過（包括其他檔案），系統會捨棄這次結果，並提示「內容已變更，請重新選取要改寫的文字。」，避免覆蓋你新改的內容。這時請重新送出一次。
* AI 改寫會保留檔案裡預選的工具。改寫結果會拿掉或更動預選工具時，系統會放棄整次改寫、內容維持不變，並顯示「這次改寫會移除或更動技能檔案內的工具標記（tool:ID），技能預選的工具將因此被移除，已放棄這次改寫。」。要拿掉預選工具，請直接在編輯器刪除該工具的標籤；只有在改寫要求裡寫出該工具的 ID 時，AI 才會照做，這時畫面會提示「AI 改寫移除了這些工具：工具名稱。如需保留，請復原或重新加入。」，可以用「復原」還原。預選工具的說明詳見上方「預選工具」。

## 版本紀錄

AI Studio 會保留技能的版本紀錄，方便使用者查看過去的技能內容，並在需要時將技能還原至指定版本。使用者可在技能清單中點選技能名稱進入詳細頁面，頁面左上角會顯示目前的版本號（例如 Version 3）。

### 查看版本紀錄

<figure><img src="../.gitbook/assets/skill_detail_version_button_v1.16.png" alt=""><figcaption></figcaption></figure>

點選右上角的 Version 按鈕可開啟版本紀錄視窗。右側會顯示各版本的版本號、建立時間與建立者資訊；點選任一版本後，左側與中央區域會顯示該版本的檔案清單與 Skill 內容預覽。

### 還原版本

<figure><img src="../.gitbook/assets/skill_version_history_v1.16.png" alt=""><figcaption></figcaption></figure>

若需要將技能還原至過去版本，可在視窗中選擇要還原的版本，確認內容後點選 **Restore（還原）**。還原後，系統會將目前技能內容更新為所選版本的內容。建議在還原前先確認版本內容是否正確，以避免覆蓋目前的編輯結果。

> 注意：還原版本會影響目前技能的內容，執行前請先確認選取的版本與內容是否符合需求。若多人共同維護同一個技能，建議在還原前先與相關維護者確認。

### 版本保留機制

每個技能最多可保留 **20** 筆版本紀錄。

當建立第 **21** 個版本時，系統會自動刪除**最舊**的版本，並保留最新的 20 筆版本紀錄。

**範例：**

若目前已有 **Version 1** 至 **Version 20** 共 20 筆版本紀錄，當您建立 **Version 21** 時，系統會自動刪除 **Version 1**，最終保留 **Version 2** 至 **Version 21**。

## 使用技能

使用位置分別有兩處：

* **Agent → 設定區的 Skill**：點擊 Skill 右側的齒輪，在彈出的 Skill 視窗勾選要使用的技能。此視窗的變更會自動儲存。

<figure><img src="../.gitbook/assets/agent_skill_setting_v1.16.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/agent_skill_config_v1.16.png" alt=""><figcaption></figcaption></figure>

* **工作流程 Agent → Workflow → LLM Node → Skill**：點選 LLM 節點，在右側設定面板開啟 Skill，並點擊齒輪後用「+ Add」加入技能。

<figure><img src="../.gitbook/assets/workflow_llm_skill_v1.16.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/workflow_skill_config_v1.16.png" alt=""><figcaption></figcaption></figure>

在 Skill 視窗中，可輸入技能名稱或群組名稱搜尋，結果會顯示技能所屬的群組。

## 沙盒執行環境

技能裡的程式（例如 `scripts/` 資料夾中的程式）會在沙盒中執行：

* 每次執行預設最長 300 秒。需要更久的工作，Agent 可以延長時間，或改成在背景執行。
* 同一段對話中，放在 `/workspace` 的檔案會保留，後續步驟可以接著讀取。
* 在對話中上傳的檔案，執行前會放在 `/workspace/檔案名稱`，技能的程式可以直接讀取。
* 沙盒可以連上網際網路，但連不到公司內網。

> 注意：Agent 的「執行 Python 程式碼」工具和技能的沙盒不同：它每次執行都會使用全新的工作目錄，上一次產生的檔案不會保留；預設最長 240 秒，最長可延長到 600 秒。

## 權限

清單權限說明請參照 [模組權限角色介紹- 技能清單權限](../ru-men-zhi-nan/quan-xian-gong-neng-jie-shao.md#ji-neng-qing-dan)。

權限設定說明請參照 [權限操作功能介紹- Root 權限](../ru-men-zhi-nan/quan-xian-cao-zuo-gong-neng-jie-shao.md#root-quan-xian)。

### 技能權限

角色權限說明請參照 [模組權限角色介紹- 技能權限](../ru-men-zhi-nan/quan-xian-gong-neng-jie-shao.md#ji-neng)。

權限設定說明請參照 [權限操作功能介紹- Object 角色權限](../ru-men-zhi-nan/quan-xian-cao-zuo-gong-neng-jie-shao.md#jue-se-quan-xian)。

## 常見問題

<details>

<summary>為什麼無法在 Agent 的技能清單內找到對應的技能?</summary>

技能是否顯示，需同時符合以下兩項條件：

1. **具備使用權限**\
   使用者或所屬組織已加入該技能的使用權限範圍。
2. **技能已啟用**\
   技能必須處於啟用狀態；若尚未啟用，將不會顯示在技能清單內。

若技能未顯示，請依序確認「使用權限」及「啟用狀態」。這裡判斷的是技能本身的設定，與所在工作空間無直接關係。

</details>

<details>

<summary>從 SkillsMP 匯入時出現「名稱已被使用」</summary>

AI Studio 裡已經有同名的技能。請在改名視窗的「名稱」欄位輸入新的名稱（需符合 [SKILL.md 命名規範](ji-neng.md#skill.md-ming-ming-gui-fan)），再點擊「匯入」。若技能清單中的匯入項目顯示「名稱已被使用，請移除後重新匯入」，請先點擊「×」移除，再重新匯入並改用其他名稱。

</details>

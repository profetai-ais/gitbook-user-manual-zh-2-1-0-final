# 工作流程模板

## 簡介

流程模板用於工作流程助手，讓使用者可透過視覺化的方式設計，如何處理使用者在工作流程助手的對話中輸入的提示詞。

> **注意**：預設情況下，僅有 AI Studio 管理員可修改這些設定。

## **建立新工作流程模板**

> 流程的編輯操作請參照[工作流程 - 建立／編輯工作流程](../agent-zhi-nan/bian-ji-gong-zuo-liu-cheng.md#jian-li-bian-ji-gong-zuo-liu-cheng)。

## **建立新模板**

![](<../.gitbook/assets/01-create-entry-full (1).png>)

![](<../.gitbook/assets/02-create-workflow-template-full (1).png>)

1. 點擊右上角「新增」按鈕，選擇「工作流程模板」
2. 「名稱」欄位中輸入模板名稱後點擊右側按鈕建立多語言標籤，請參閱 [多國語言設定](gong-zuo-liu-cheng-mu-ban-guan-li.md#duo-guo-yu-yan-she-ding)
3. 「描述」欄位中輸入模板描述後點擊右側按鈕建立多語言標籤，請參閱 [多國語言設定](gong-zuo-liu-cheng-mu-ban-guan-li.md#duo-guo-yu-yan-she-ding)
4. 點選 "確定" 按鈕完成新增，新建立的流程將出現於模板列表中，點擊名稱可開啟編輯畫面

#### 多國語言設定

![](<../.gitbook/assets/03-language-settings-full (1).png>)

1. 點擊畫面的「地球」按鈕進行自動翻譯，使用者也可以手動編輯內容
2. 自動翻譯完成後點擊「確定」按鈕，儲存內容

> 注意：「模型」選單中的大語言模型選項請依實際安裝環境的配置為主，說明文件內呈現的選項僅供參考。

## 透過 Agent 建立模板

不想自己拉節點時，可以用對話請 Workflow Builder 幫你畫流程。

<figure><img src="../.gitbook/assets/14_gong-zuo-liu-cheng-mu-ban-guan-li_with-agent.png" alt=""><figcaption></figcaption></figure>

1. 點擊右上角「新增」按鈕，選擇「透過 Agent」。
2. 系統會先建立一個空白流程（名稱為「Workflow」加上建立時間，之後可以改名），開啟編輯器並打開 Workflow Builder 面板。
3. 在面板描述你想做的流程，確認 AI 畫好的內容後，點擊工具列的「儲存」。

Workflow Builder 的完整操作請參照[工作流程 - 用 Workflow Builder 建立與修改流程](../agent-zhi-nan/bian-ji-gong-zuo-liu-cheng.md#yong-workflow-builder-jian-li-yu-xiu-gai-liu-cheng)。

> 注意：只有管理員與領域使用者看得到「透過 Agent」。若離開時流程仍是空白、也沒有和 Workflow Builder 對話過，這個空白流程會自動刪除。

## **匯入模板**

![](<../.gitbook/assets/04-import-entry-full (1).png>)

![](<../.gitbook/assets/05-import-template-full (1).png>)

此選項讓使用者從檔案匯入一個工作流程模板到新的流程中編輯。

1. 點擊右上角「新增」按鈕，選擇「從裝置」
2. 點擊 "檔案上傳區" 選擇要匯入的模板檔案 (副檔名為 `.pwflow` 的檔案)
3. 「名稱」欄位中輸入模板名稱後點擊右側按鈕建立多語言標籤，請參閱 [多國語言設定](gong-zuo-liu-cheng-mu-ban-guan-li.md#duo-guo-yu-yan-she-ding)
4. 「描述」欄位中輸入模板描述後點擊右側按鈕建立多語言標籤，請參閱 [多國語言設定](gong-zuo-liu-cheng-mu-ban-guan-li.md#duo-guo-yu-yan-she-ding)
5. 再點擊一次 "確定" 按鈕完成新增，新建立的流程將出現於模板列表中

## 權限

清單權限說明請參照 [模組權限角色介紹- 工作流程模板清單權限](../ru-men-zhi-nan/quan-xian-gong-neng-jie-shao.md#gong-zuo-liu-cheng-mu-ban-qing-dan)。

權限設定說明請參照 [權限操作功能介紹- Root 權限](../ru-men-zhi-nan/quan-xian-cao-zuo-gong-neng-jie-shao.md#root-quan-xian) 。

### 工作流程模板權限

角色權限說明請參照 [模組權限角色介紹- 工作流程模板權限](../ru-men-zhi-nan/quan-xian-gong-neng-jie-shao.md#gong-zuo-liu-cheng-mu-ban) 。

權限設定說明請參照 [權限操作功能介紹- Object 角色權限](../ru-men-zhi-nan/quan-xian-cao-zuo-gong-neng-jie-shao.md#jue-se-quan-xian) 。

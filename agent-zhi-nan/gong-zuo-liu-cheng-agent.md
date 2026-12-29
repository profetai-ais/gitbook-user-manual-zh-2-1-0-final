---
description: 工作流程 Agent 讓使用者以建立流程的方式，設計 Agent 可如何透過 AI Studio 提供的功能元件完成使用者的複雜任務。
---

# 工作流程 Agent

## **基本設定**

<figure><img src="../.gitbook/assets/image (698).png" alt=""><figcaption></figcaption></figure>

工作流程 Agent 首頁主要分為幾個部分，如下所示：

1. **Agent 功能選項**：功能選項區包含以下連結，每個連結都會開啟對應的設定頁面
2. **基本資訊**：可察看 Agent 名稱、建立和編輯時間與人員和啟用狀態
3. **應用設置：** 根據 Agent 類型提供 Agent 行為的相關設定
4. **調試預覽：** 讓使用者測試問答結果是否如預期

## **對話面板**

對話面板內有提示詞模板、歡迎頁面以及操作選單設定。

### **提示詞模板**

在這裡新增只給這個 Agent 使用的提示詞模板，使用者對話時可以從輸入框的提示詞模板選單「Agent 提示」分頁選用，填寫欄位後快速送出問題。模板直接存在這個 Agent 底下，新增、編輯、刪除都會立即生效。操作方式與聊天 Agent 相同，詳見 [聊天 Agent - 提示詞模板](liao-tian-agent.md#ti-shi-ci-mu-ban)。

![Agent 對話面板的提示詞模板清單](../.gitbook/assets/18-prompt-template-list.jpg)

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

開啟後，使用者可以在對話輸入框上傳檔案。檔案上傳後，**Agent 會根據檔案類型和使用者的問題，自動判斷怎麼處理**，例如直接讀取檔案內容，或呼叫合適的工具。

#### **用預設工具解析 Excel**

開啟後，Agent 會用系統預設的工具解析對話中的 Excel 與 CSV 附件。預設為開啟。

關閉後，Agent 會改用「執行 Python 程式碼」工具、技能或檔案轉出的文字來處理這些附件；PDF 等其他類型的附件不受影響。想讓 Agent 用程式處理較複雜的表格時可以關閉。

#### **Canvas**

啟用後，在對話輸入選單中顯示 Canvas 選項。

建立 Agent 時，Canvas 開關會預設為開啟。

#### **GenBI**

開啟後，使用者可以在對話中選擇根據工具回傳的原始資料產生 GenBI 儀表板。工作流程 Agent 預設為關閉；開啟後，還要在流程的 LLM 節點開啟「GenBI」，詳見[工作流程節點設定](gong-zuo-liu-cheng-jie-dian-she-ding.md)。

> 注意：管理員在[配置](../xi-tong-she-ding-zhi-nan/pei-zhi.md)中關閉「允許在對話中產生 GenBI 儀表板」時，不會出現這個開關。

### **對話顯示**

<figure><img src="../.gitbook/assets/image (690).png" alt=""><figcaption></figcaption></figure>

#### **人工互動**

開啟後，當 Agent 需要使用者參與決策、確認操作或提供額外資訊時，會於回覆下方顯示互動卡片（Action Card）。使用者可依需求完成互動，或略過卡片繼續對話。

#### **執行過程**

開啟後，Agent 每次回覆時都會顯示執行過程，包括思考流程、工具執行、關鍵步驟及執行狀態，協助了解 Agent 如何完成本次任務。執行過程會隨著回覆內容同步更新，思考中的提示文字會接在已產生的內容下方顯示。

#### **知識庫來源**

開啟後，使用者可以點擊 Agent 回覆中的知識庫引用來源，查看來源檔案。

關閉後，回覆中仍會顯示知識庫引用來源，但會變成灰色、無法點擊查看來源檔案；將滑鼠移到引用來源上，會顯示「知識庫來源已關閉，無法查看來源檔案。」。Agent 管理員與 Agent 編輯者仍可以在會話日誌中查看引用了哪些知識庫。

## **調試預覽**

<figure><img src="../.gitbook/assets/image (691).png" alt=""><figcaption></figcaption></figure>

使用此區塊測試 Agent 回覆並據此調整設定。

### 切換與刪除測試對話

<figure><img src="../.gitbook/assets/debug-preview-sessions.png" alt=""><figcaption></figcaption></figure>

調試預覽會保留每一段測試對話。切換到 Agent 的其他設定頁面再回來，對話仍會保留，可以接續測試；也可以切換回先前的測試對話繼續提問。

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>測試對話</td><td>點擊標題旁的下拉選單，可切換到這個 Agent 的其他測試對話。對話名稱會依第一個問題自動產生，選單只會列出你自己的測試對話</td></tr><tr><td>2</td><td>刪除</td><td>將滑鼠移到選單中的對話上，點擊垃圾桶圖示即可刪除</td></tr><tr><td>3</td><td>開啟新對話</td><td>開始一段新的測試對話</td></tr><tr><td>4</td><td>對話檔案</td><td>查看這段測試對話中上傳或產生的檔案</td></tr></tbody></table>

> 注意：在調試預覽刪除測試對話，只會從選單中移除。會話日誌仍會保存這段對話的完整內容，來源標示為「除錯預覽」，詳見[會話日誌](dui-hua-ri-zhi.md)。

若測試時出現錯誤訊息，可將滑鼠移到錯誤訊息上，點擊燈泡按鈕詢問 Copilot，詳見 [遇到錯誤時詢問 Copilot](../ping-tai-zhi-nan/ai-studio-copilot.md#yu-dao-cuo-wu-shi-xun-wen-copilot)。

### **調試預覽**檔案上傳的方式

* 可點擊對話框的加號（+）上傳檔案

<figure><img src="../.gitbook/assets/image (696).png" alt=""><figcaption></figcaption></figure>

* 亦支援拖拉檔案上傳的方式

<figure><img src="../.gitbook/assets/image (697).png" alt=""><figcaption></figcaption></figure>

> 請注意：在調試預覽上傳或產生的檔案僅保留 30 分鐘。

## 工作流程設定

Agent 功能選項中的「工作流程設定」用於編輯 Agent 的工作流程，點擊後即開啟與此 Agent 綁定的工作流程的編輯畫面。

> 流程編輯的畫面說明與操作，請見[工作流程](bian-ji-gong-zuo-liu-cheng.md)。

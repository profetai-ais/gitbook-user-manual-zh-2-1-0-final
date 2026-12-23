---
description: 本頁將介紹 Root 權限與 Object 權限的操作方式。
---

# 權限操作功能介紹

## **Root 權限**

### **開啟位置**

Root 的權限設置會位於模組的右上角更多按鈕，點擊後即可開啟權限管理視窗。

![Root 權限入口](../.gitbook/assets/root-01-open.png)

### 頁面導覽

![Root 權限頁面導覽](../.gitbook/assets/root-02-guide.png)

| 項目 | 操作名稱    | 說明                             |
| -- | ------- | ------------------------------ |
| 1  | 選擇使用者   | 搜尋名稱或帳號加入使用者                   |
| 2  | 選擇權限    | 選擇欲配置的清單權限                     |
| 3  | 已加入的使用者 | 檢視已加入的使用者資訊以及其權限設定，可調整權限或移除使用者 |

### **新增成員**

![Root 權限新增成員](../.gitbook/assets/root-03-add.png)

1. 輸入關鍵字搜尋欲加入的使用者
2. 設定加入權限
3. 點擊「新增」完成設定。對方不需要重新登入，等約一分鐘再重新整理頁面（F5），權限就會生效

### **調整成員權限**

![Root 權限調整成員](../.gitbook/assets/root-04-adjust.png)

1. 找到欲調整權限的目標使用者
2. 點擊右側下拉選單，調整權限

### **移除成員**

![Root 權限移除成員](../.gitbook/assets/root-05-remove.png)

1. 找到欲移除的目標使用者
2. 點擊右側下拉選單，選擇移除

## Object 權限

不同功能中的 Object 權限可能採用不同的權限模式。常見模式包含角色型權限與存取權限兩種。

### **開啟位置**

權限設定位於模組的物件內，點擊目標物件後，選擇內頁的權限分頁，即可檢視權限管理頁面，這裡以 Agent 模組為範例。

<figure><img src="../.gitbook/assets/image (619).png" alt=""><figcaption></figcaption></figure>

### 角色權限

角色權限會依照不同角色區分使用者可執行的操作。每個物件可設定 2 至 3 種權限角色，建立者可以透過「權限」授予其他使用者存取權限。具備較高權限的使用者通常可以管理物件設定、調整內容或維護授權對象；具備較低權限的使用者則可能只能查看或使用該物件。

常見情境包含：

* 可管理該物件
* 可編輯該物件
* 可檢視或使用該物件

> 請注意：實際角色名稱與可操作範圍會依功能設計而不同（角色定義請參考[模組權限角色介紹](quan-xian-gong-neng-jie-shao.md)）。

### 頁面導覽

<figure><img src="../.gitbook/assets/image (620).png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th>項目</th><th>操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>編輯表格</td><td>允許使用者編輯表格的呈現方式</td></tr><tr><td>2</td><td>刷新</td><td>點擊後刷新列表</td></tr><tr><td>3</td><td>內容篩選</td><td>進階篩選指定內容</td></tr><tr><td>4</td><td>批次刪除</td><td>勾選項目後左上角的刪除按鈕便會顯示，可讓使用者刪除多個項目</td></tr><tr><td>5</td><td>搜尋欄位</td><td>搜尋名稱</td></tr><tr><td>6</td><td>邀請</td><td>邀請組織 / 成員</td></tr><tr><td>7</td><td>動作</td><td>轉移您的角色或刪除選定的使用者</td></tr></tbody></table>

#### **新增成員**

<figure><img src="../.gitbook/assets/image (621).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (622).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (623).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (624).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (625).png" alt=""><figcaption></figcaption></figure>

1. 點擊「新增」，開啟新增成員的視窗
2. 輸入框能搜尋組織或使用者
3. 選擇對應的權限
4. 這裡有兩種方式可以選擇組織/使用者
   * 點擊使用組織搜尋
   * 輸入關鍵字跳出對應的組織/使用者，可點選右邊的層級按鈕確認角色的層級
5. 選擇目標組織/使用者後，可點擊標籤打開檢視選單，檢視組織層級及角色內的所有使用者
6. 點擊「新增」按鈕，完成邀請

> 注意：已選取的組織或使用者會在清單中顯示勾選狀態，組織清單也可以一次全選。已選項目會顯示在輸入框中，最多顯示三行，超過的數量以「+N」表示。

#### **調整成員權限**

<figure><img src="../.gitbook/assets/image (626).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (627).png" alt=""><figcaption></figcaption></figure>

1. 找到欲調整權限的目標組織/使用者，對其點擊編輯按鈕
2. 調整權限
3. 點擊儲存，完成設定

#### **轉移擁有者**

<figure><img src="../.gitbook/assets/image (629).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (630).png" alt=""><figcaption></figcaption></figure>

1. 找到欲轉移擁有權的目標使用者，對其點擊轉移權限按鈕
2. 確認轉移的使用者資訊
3. 點擊轉移，完成設定

> 注意：
>
> 1. 轉移擁有者功能僅能對使用者使用，您無法轉移擁有者給組織。
> 2. 轉移擁有者後，object 的擁有者與創建者將自動變更為新使用者，您的 object 權限仍會維持轉移前的設定。

#### **加入成員的最愛** <a href="#jia-ru-cheng-yuan-de-zui-ai" id="jia-ru-cheng-yuan-de-zui-ai"></a>

可以把這個物件一次加入多位成員的「我的最愛」，成員登入後就能直接找到，不必自己搜尋。例如部門主管建立了一個報價 Agent，可以一次加進整個業務部同仁的我的最愛。

支援的物件：Agent、知識庫、技能、提示詞模板。工具不支援。

![Agent 權限頁的加入成員的最愛操作](../.gitbook/assets/01-permission-favorites-controls.jpg)

![加入成員的最愛確認視窗](../.gitbook/assets/02-permission-favorites-confirmation.jpg)

1. 在權限分頁的成員清單中：
   * 加入一位：將滑鼠移到該組織／使用者那一列，點擊「加入成員的最愛」。
   * 加入多位：先勾選成員，再點擊清單上方的「加入成員的最愛」。
2. 確認視窗會顯示「將此資源加入 N 位成員的最愛？」，點擊 **加入**。
3. 完成後畫面會顯示「已加入 N 位成員的最愛。」；原本就收藏的成員會略過，並另外顯示略過的人數。

> 注意：
>
> * 只有能管理這個物件成員的人看得到「加入成員的最愛」。
> * 選取組織、部門或角色時，會加入**當下**的成員；之後才加入該組織的人不會自動收到。
> * 系統會逐一確認每位成員對這個物件的權限，沒有存取權限的成員不會被加入，畫面會列出未能加入的成員與原因，例如「沒有此資源的存取權限。」
> * 加入我的最愛不會改變成員的權限；成員之後失去權限時，也無法透過我的最愛使用這個物件。
> * Agent 若已被成員放進自己的其他資料夾，會略過、不搬動位置。

#### **移除成員**

<figure><img src="../.gitbook/assets/image (631).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (632).png" alt=""><figcaption></figcaption></figure>

1. 找到欲移除的目標組織/使用者，對其點擊移除按鈕
2. 再次確認是否移除該對象，點擊移除按鈕

### 存取權限

存取權限可授予組織或個人使用者；若授予組織，則組織內所有使用者皆擁有該資料使用權限。這裡以知識庫的數據集作為範例。

{% hint style="info" %}
擁有存取權限設定的 object 在 AI Studio 內目前有**知識庫的數據集**，以及 **MCP 的 MCP 工具。**
{% endhint %}

#### **新增成員**

<figure><img src="../.gitbook/assets/image (633).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (634).png" alt=""><figcaption></figcaption></figure>

1. 點擊「知識設定選單」中的 _資料集存取權限_ 項目
2. 點擊「批次新增權限」按鈕，為數據集批次新增權限
3. 在「資料集」區域中選擇要設定權限的檔案
4. 在右側區域點擊「組織」標籤頁，勾選要授予權限的組織層級
5. 在右側區域點擊「使用者」標籤頁選擇要授予權限的使用者
6. 在「使用者選單」中搜尋要新增的使用者
7. 完成組織與使用者的變更後點擊「ok」按鈕保留設定

#### **移除成員**

<figure><img src="../.gitbook/assets/image (635).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (635).png" alt=""><figcaption></figcaption></figure>

1. 對要移除的數據集點擊編輯按鈕
2. 選擇要移除的組織或使用者，對其點擊移除按鈕
3. 點擊儲存，完成設定

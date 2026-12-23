---
description: 本頁面將介紹各個模組的權限功能說明。
---

# 模組權限角色介紹

## **Agent 模組權限**

### **Agent 清單**

以下表格描述的是「Agent 清單」層級可以做的事情。你可以把「Agent 清單」當成一個管理範圍：能不能建立項目、能不能管理成員、能不能檢視/編輯所有項目，取決於你在此功能清單被授予的角色。

<figure><img src="../.gitbook/assets/image (594).png" alt=""><figcaption></figcaption></figure>

<table data-full-width="true"><thead><tr><th>角色</th><th>Agent 清單管理者</th><th>Agent 清單使用者</th></tr></thead><tbody><tr><td><strong>說明</strong></td><td>可操作 Agent 清單與 Agent 全部功能的角色</td><td>可建立與編輯屬於自己的 Agent 的角色</td></tr><tr><td><strong>建立 Agent</strong></td><td>O</td><td>O</td></tr><tr><td><strong>管理 Agent 清單成員</strong></td><td>O</td><td>X</td></tr><tr><td><strong>檢視所有 Agent</strong></td><td>O</td><td>X</td></tr><tr><td><strong>編輯所有 Agent</strong></td><td>O</td><td>X</td></tr></tbody></table>

### Agent

以下表格描述的是「Agent」層級可以做的事情。這一層通常由「Agent 管理者」或「Agent 編輯者」負責管理成員，將適合的權限分配給編輯者或使用者。

<figure><img src="../.gitbook/assets/image (595).png" alt=""><figcaption></figcaption></figure>

<table data-full-width="true"><thead><tr><th>角色</th><th>Agent 管理者</th><th>Agent 編輯者</th><th>Agent 使用者</th></tr></thead><tbody><tr><td><strong>說明</strong></td><td>擁有完整的 Agent 控制權</td><td>可協助管理 Agent 的使用與內容調整</td><td>僅能在工作空間使用 Agent 的角色</td></tr><tr><td><strong>在工作空間使用 Agent</strong></td><td>O</td><td>O</td><td>O</td></tr><tr><td><strong>在 Agent 清單檢視 Agent</strong></td><td>O</td><td>O</td><td>X</td></tr><tr><td><strong>管理 Agent 成員</strong></td><td>O</td><td>O</td><td>X</td></tr><tr><td><strong>編輯 Agent</strong></td><td>O</td><td>O</td><td>X</td></tr><tr><td><strong>刪除 Agent</strong></td><td>O</td><td>X</td><td>X</td></tr></tbody></table>

> 注意：Agent 管理者和 Agent 編輯者即使沒有某個知識庫、工具、技能、子 Agent 或提示詞模板的使用權限，仍可以在 Agent 設定中將該項目移除。

## **知識庫模組權限**

### 知識庫清單

以下表格描述的是「知識庫清單」層級可以做的事情。你可以把「知識庫清單」當成一個管理範圍：能不能建立項目、能不能管理成員、能不能檢視/編輯所有項目，取決於你在此功能清單被授予的角色。

<figure><img src="../.gitbook/assets/image (596).png" alt=""><figcaption></figcaption></figure>

<table data-full-width="true"><thead><tr><th>角色</th><th>知識庫清單管理者</th><th>知識庫清單使用者</th></tr></thead><tbody><tr><td><strong>說明</strong></td><td>可操作知識庫與知識全部功能的角色</td><td>可建立與編輯屬於自己的知識的角色</td></tr><tr><td><strong>建立知識</strong></td><td>O</td><td>O</td></tr><tr><td><strong>管理知識庫成員</strong></td><td>O</td><td>X</td></tr><tr><td><strong>檢視所有知識</strong></td><td>O</td><td>X</td></tr><tr><td><strong>編輯所有知識</strong></td><td>O</td><td>X</td></tr></tbody></table>

### 知識

以下表格描述的是「知識」層級可以做的事情。這一層通常由「知識管理者」或「知識編輯者」負責管理成員，將適合的權限分配給編輯者或使用者。

<figure><img src="../.gitbook/assets/image (597).png" alt=""><figcaption></figcaption></figure>

<table data-full-width="true"><thead><tr><th>角色</th><th>知識管理者</th><th>知識編輯者</th><th>知識使用者</th></tr></thead><tbody><tr><td><strong>說明</strong></td><td>擁有完整的知識控制權</td><td>可協助管理知識的內容調整</td><td>僅能讀取知識的角色</td></tr><tr><td><strong>可在 Agent 新增知識</strong></td><td>O</td><td>O</td><td>O</td></tr><tr><td><strong>在知識庫清單檢視知識</strong></td><td>O</td><td>O</td><td>X</td></tr><tr><td><strong>管理知識成員</strong></td><td>O</td><td>O</td><td>X</td></tr><tr><td><strong>編輯知識</strong></td><td>O</td><td>O</td><td>X</td></tr><tr><td><strong>刪除知識</strong></td><td>O</td><td>X</td><td>X</td></tr></tbody></table>

### **數據集**

透過將使用者、群組或組織指派給資料集，管理員可以控制哪些使用者可以在其他功能（例如代理設定、測試或其他基於知識的功能）中使用該資料集。

<figure><img src="../.gitbook/assets/image (598).png" alt=""><figcaption></figcaption></figure>

儲存權限設定後，選定的使用者、群組或組織將能夠在受支援的功能中存取和使用該資料集。

## **技能模組權限**

### **技能清單**

以下表格描述的是「技能清單」層級可以做的事情。你可以把「技能清單」當成一個管理範圍：能不能建立項目、能不能管理成員、能不能檢視/編輯所有項目，取決於你在此功能清單被授予的角色。

<figure><img src="../.gitbook/assets/image (599).png" alt=""><figcaption></figcaption></figure>

<table data-full-width="true"><thead><tr><th>角色</th><th>技能清單管理者</th><th>技能清單使用者</th></tr></thead><tbody><tr><td><strong>說明</strong></td><td>可操作技能清單與技能全部功能的角色</td><td>可建立與編輯屬於自己的技能的角色</td></tr><tr><td><strong>建立技能</strong></td><td>O</td><td>O</td></tr><tr><td><strong>管理技能成員</strong></td><td>O</td><td>X</td></tr><tr><td><strong>檢視所有技能</strong></td><td>O</td><td>X</td></tr><tr><td><strong>編輯所有技能</strong></td><td>O</td><td>X</td></tr></tbody></table>

### **技能**

以下表格描述的是「技能」層級可以做的事情。這一層通常由「技能管理者」或「技能編輯者」負責管理成員，將適合的權限分配給編輯者或使用者。

<figure><img src="../.gitbook/assets/image (600).png" alt=""><figcaption></figcaption></figure>

<table data-full-width="true"><thead><tr><th>角色</th><th>技能管理者</th><th>技能編輯者</th><th>技能使用者</th></tr></thead><tbody><tr><td><strong>說明</strong></td><td>擁有完整的技能控制權</td><td>可協助管理技能的內容調整</td><td>僅能讀取技能的角色</td></tr><tr><td><strong>可在 Agent 新增技能</strong></td><td>O</td><td>O</td><td>O</td></tr><tr><td><strong>在技能清單檢視技能</strong></td><td>O</td><td>O</td><td>X</td></tr><tr><td><strong>設定技能成員</strong></td><td>O</td><td>O</td><td>X</td></tr><tr><td><strong>編輯技能</strong></td><td>O</td><td>O</td><td>X</td></tr><tr><td><strong>刪除技能</strong></td><td>O</td><td>X</td><td>X</td></tr><tr><td><strong>匯出技能</strong></td><td>O</td><td>O</td><td>X</td></tr></tbody></table>

## **MCP 模組權限**

### **MCP 清單**

以下表格描述的是「**MCP** 清單」層級可以做的事情。你可以把「**MCP** 清單」當成一個管理範圍：能不能建立項目、能不能管理成員、能不能檢視/編輯所有項目，取決於你在此功能清單被授予的角色。

<figure><img src="../.gitbook/assets/image (601).png" alt=""><figcaption></figcaption></figure>

<table data-full-width="true"><thead><tr><th>角色</th><th>MCP 清單管理者</th><th>MCP 清單使用者</th></tr></thead><tbody><tr><td><strong>說明</strong></td><td>可操作 MCP 清單與 MCP 全部功能的角色</td><td>可建立與編輯屬於自己的 MCP 的角色</td></tr><tr><td><strong>建立 MCP</strong></td><td>O</td><td>O</td></tr><tr><td><strong>管理 MCP 成員</strong></td><td>O</td><td>X</td></tr><tr><td><strong>檢視所有 MCP</strong></td><td>O</td><td>X</td></tr><tr><td><strong>編輯所有 MCP</strong></td><td>O</td><td>X</td></tr></tbody></table>

### **MCP**

以下表格描述的是「MCP」層級可以做的事情。這一層通常由「MCP 管理者」或「MCP 編輯者」負責管理成員，將適合的權限分配給編輯者或使用者。

<figure><img src="../.gitbook/assets/image (602).png" alt=""><figcaption></figcaption></figure>

<table data-full-width="true"><thead><tr><th>角色</th><th>MCP 管理者</th><th>MCP 編輯者</th><th>MCP 使用者</th></tr></thead><tbody><tr><td><strong>說明</strong></td><td>擁有完整的 MCP 控制權</td><td>可協助管理 MCP 的內容調整</td><td>僅能讀取 MCP 的角色</td></tr><tr><td><strong>可在 Agent 新增 MCP</strong></td><td>O</td><td>O</td><td>O</td></tr><tr><td><strong>在 MCP 清單檢視 MCP</strong></td><td>O</td><td>O</td><td>X</td></tr><tr><td><strong>設定 MCP 成員</strong></td><td>O</td><td>O</td><td>X</td></tr><tr><td><strong>編輯 MCP</strong></td><td>O</td><td>O</td><td>X</td></tr><tr><td><strong>刪除 MCP</strong></td><td>O</td><td>X</td><td>X</td></tr></tbody></table>

### MCP 工具

透過將使用者、群組或組織指派給工具，管理員可以控制哪些使用者可以在其他功能（例如代理設定、測試或其他基於工具的功能）中使用該工具。

<figure><img src="../.gitbook/assets/image (603).png" alt=""><figcaption></figcaption></figure>

儲存權限設定後，選定的使用者、群組或組織將能夠在受支援的功能中存取和使用該工具。

## **A2A 模組權限**

### **A2A 清單**

以下表格描述的是「A2A 清單」層級可以做的事情。你可以把「A2A 清單」當成一個管理範圍：能不能新增外部 Agent、能不能管理成員、能不能檢視/編輯所有外部 Agent，取決於你在此功能清單被授予的角色。這一層由管理員在 A2A 清單右上角「⋮」設定。

<figure><img src="../.gitbook/assets/image (99).png" alt=""><figcaption></figcaption></figure>

<table data-full-width="true"><thead><tr><th>角色</th><th>A2A 清單管理者</th><th>A2A 清單使用者</th></tr></thead><tbody><tr><td><strong>說明</strong></td><td>可操作 A2A 清單與所有外部 Agent 的角色</td><td>可新增與編輯屬於自己的外部 Agent 的角色</td></tr><tr><td><strong>新增外部 Agent</strong></td><td>O</td><td>O</td></tr><tr><td><strong>管理 A2A 清單成員</strong></td><td>O</td><td>X</td></tr><tr><td><strong>檢視所有外部 Agent</strong></td><td>O</td><td>X</td></tr><tr><td><strong>編輯所有外部 Agent</strong></td><td>O</td><td>X</td></tr></tbody></table>

### **A2A**

以下表格描述的是單筆外部 Agent 層級可以做的事情。在 A2A 清單點擊外部 Agent 的名稱進入詳情頁，切換到「權限」分頁即可設定。新增外部 Agent 的人會自動成為這筆外部 Agent 的「Agent 管理員」，並標示為擁有者；這一層通常由「Agent 管理員」或「Agent 編輯者」負責管理成員，將適合的權限分配給編輯者或使用者。

<figure><img src="../.gitbook/assets/image (100).png" alt=""><figcaption></figcaption></figure>

<table data-full-width="true"><thead><tr><th>角色</th><th>Agent 管理員</th><th>Agent 編輯者</th><th>Agent 使用者</th></tr></thead><tbody><tr><td><strong>說明</strong></td><td>擁有這筆外部 Agent 的完整控制權</td><td>可協助管理外部 Agent 的設定與成員</td><td>僅能使用外部 Agent 的角色</td></tr><tr><td><strong>可在 Agent 的「協作」加入外部 Agent</strong></td><td>O</td><td>O</td><td>O</td></tr><tr><td><strong>在 A2A 清單檢視外部 Agent</strong></td><td>O</td><td>O</td><td>O</td></tr><tr><td><strong>設定外部 Agent 成員</strong></td><td>O</td><td>O</td><td>X</td></tr><tr><td><strong>編輯外部 Agent</strong></td><td>O</td><td>O</td><td>X</td></tr><tr><td><strong>刪除外部 Agent</strong></td><td>O</td><td>X</td><td>X</td></tr></tbody></table>

> 注意：
>
> * 對話時，Agent 能不能把問題委派給外部 Agent，是依「提問的人」有沒有這筆外部 Agent 的使用權限判斷。
> * 只有擁有者或 A2A 清單管理者可以把擁有者轉移給其他成員。

外部 Agent 的新增與管理方式，請參照 [A2A - 權限](../neng-li-zhi-nan/a2a.md#quan-xian)。

## **工作流程模板模組權限**

### **工作流程模板清單**

以下表格描述的是「工作流程模板清單」層級可以做的事情。你可以把「工作流程模板清單」當成一個管理範圍：能不能建立項目、能不能管理成員、能不能檢視/編輯所有項目，取決於你在此功能清單被授予的角色。

<figure><img src="../.gitbook/assets/image (604).png" alt=""><figcaption></figcaption></figure>

<table data-full-width="true"><thead><tr><th>角色</th><th>工作流程模板清單管理員</th><th>工作流程模板清單使用者</th></tr></thead><tbody><tr><td><strong>說明</strong></td><td>可操作工作流程模板清單與工作流程全部模板功能的角色</td><td>可建立與編輯屬於自己的工作流程模板的角色</td></tr><tr><td><strong>建立工作流程模板</strong></td><td>O</td><td>O</td></tr><tr><td><strong>管理工作流程模板清單成員</strong></td><td>O</td><td>X</td></tr><tr><td><strong>檢視所有工作流程模板</strong></td><td>O</td><td>X</td></tr><tr><td><strong>編輯所有工作流程模板</strong></td><td>O</td><td>X</td></tr></tbody></table>

### 工作流程模板

以下表格描述的是「工作流程模板」層級可以做的事情。這一層通常由「工作流程模板管理者」或「工作流程模板編輯者」負責管理成員，將適合的權限分配給編輯者或使用者。

<figure><img src="../.gitbook/assets/image (605).png" alt=""><figcaption></figcaption></figure>

<table data-full-width="true"><thead><tr><th>角色</th><th>工作流程模板管理者</th><th>工作流程模板編輯者</th><th>工作流程模板使用者</th></tr></thead><tbody><tr><td><strong>說明</strong></td><td>擁有完整的工作流程模板控制權</td><td>可協助管理工作流程模板的內容調整</td><td>僅能讀取工作流程模板的角色</td></tr><tr><td><strong>可在工作空間使用工作流程模板</strong></td><td>O</td><td>O</td><td>O</td></tr><tr><td><strong>在工作流程模板清單檢視工作流程模板</strong></td><td>O</td><td>O</td><td>X</td></tr><tr><td><strong>設定工作流程模板成員</strong></td><td>O</td><td>O</td><td>X</td></tr><tr><td><strong>編輯工作流程模板</strong></td><td>O</td><td>O</td><td>X</td></tr><tr><td><strong>刪除工作流程模板</strong></td><td>O</td><td>X</td><td>X</td></tr></tbody></table>

## **提示詞模板模組權限**

### **提示詞模板清單**

以下表格描述的是「提示詞模板清單」層級可以做的事情。你可以把「提示詞模板清單」當成一個管理範圍：能不能建立項目、能不能管理成員、能不能檢視/編輯所有項目，取決於你在此功能清單被授予的角色。

<figure><img src="../.gitbook/assets/image (606).png" alt=""><figcaption></figcaption></figure>

<table data-full-width="true"><thead><tr><th>角色</th><th>提示詞模板清單管理員</th><th>提示詞模板清單使用者</th></tr></thead><tbody><tr><td><strong>說明</strong></td><td>可操作提示詞模板清單與提示詞模板全部功能的角色</td><td>可建立與編輯屬於自己的提示詞模板的角色</td></tr><tr><td><strong>建立提示詞模板</strong></td><td>O</td><td>O</td></tr><tr><td><strong>管理提示詞模板清單成員</strong></td><td>O</td><td>X</td></tr><tr><td><strong>檢視所有提示詞模板</strong></td><td>O</td><td>X</td></tr><tr><td><strong>編輯所有提示詞模板</strong></td><td>O</td><td>X</td></tr></tbody></table>

### 提示詞模板

以下表格描述的是「提示詞模板」層級可以做的事情。這一層通常由「提示詞模板管理者」或「提示詞模板編輯者」負責管理成員，將適合的權限分配給編輯者或使用者。

<figure><img src="../.gitbook/assets/image (607).png" alt=""><figcaption></figcaption></figure>

<table data-full-width="true"><thead><tr><th>角色</th><th>提示詞模板管理者</th><th>提示詞模板編輯者</th><th>提示詞模板使用者</th></tr></thead><tbody><tr><td><strong>說明</strong></td><td>擁有完整的提示詞模板控制權</td><td>可協助管理提示詞模板的內容調整</td><td>僅能讀取提示詞模板的角色</td></tr><tr><td><strong>可在工作空間使用提示詞模板</strong></td><td>O</td><td>O</td><td>O</td></tr><tr><td><strong>在提示詞模板清單檢視提示詞模板</strong></td><td>O</td><td>O</td><td>X</td></tr><tr><td><strong>設定提示詞模板成員</strong></td><td>O</td><td>O</td><td>X</td></tr><tr><td><strong>編輯提示詞模板</strong></td><td>O</td><td>O</td><td>X</td></tr><tr><td><strong>刪除提示詞模板</strong></td><td>O</td><td>X</td><td>X</td></tr></tbody></table>

## **模型模組權限**

{% hint style="info" %}
模型模組只開放給 AI Studio 管理員使用，因此沒有模組清單權限設定。
{% endhint %}

### **模型**

以下表格描述的是「模型」層級可以做的事情。這一層通常由「模型指派者」負責管理成員，將適合的權限分配給使用者。

<figure><img src="../.gitbook/assets/image (608).png" alt=""><figcaption></figcaption></figure>

<table data-full-width="true"><thead><tr><th>角色</th><th>模型指派者</th><th>模型使用者</th></tr></thead><tbody><tr><td><strong>說明</strong></td><td>可管理模型設定與模型清單，並使用可存取的模型</td><td>可使用可存取的模型，但無法管理模型</td></tr><tr><td><strong>在工作空間中問答使用模型的 Agent</strong></td><td>O</td><td>O</td></tr><tr><td><strong>可在模型清單中選取模型</strong></td><td>O</td><td>X</td></tr></tbody></table>

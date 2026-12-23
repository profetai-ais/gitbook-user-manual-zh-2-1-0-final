---
description: 本頁面用於集中管理系統所需的金鑰（API Key）。透過此頁可新增、檢視與刪除金鑰，確保系統服務能安全且正確地運作。
---

# 金鑰

> 注意：此頁在 1.18.0 以前的介面名稱為「密鑰管理」，功能不變。

## 頁面導覽

在左側選單點選「系統設定」群組中的「金鑰」，畫面會顯示目前已建立的金鑰清單，欄位說明如下：

<figure><img src="../.gitbook/assets/image (756).png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="210">名稱</th><th>說明</th></tr></thead><tbody><tr><td>類型</td><td>金鑰類型（例如 SERPER、LiteLLM），代表此金鑰所對應的服務種類，各類型的用途請參照下方「金鑰類型」</td></tr><tr><td>名稱</td><td>金鑰名稱，用於識別此 API Key 的用途</td></tr><tr><td>金鑰</td><td>API Key 值，為安全考量僅以遮罩方式顯示</td></tr><tr><td>租戶 ID</td><td>所屬租戶識別碼</td></tr><tr><td>到期日</td><td>金鑰到期時間</td></tr><tr><td>建立者</td><td>建立者</td></tr><tr><td>建立日期</td><td>建立時間</td></tr><tr><td>修改日期</td><td>最後更新時間</td></tr></tbody></table>

每一列最右側有垃圾桶圖示，可刪除該金鑰。

### 金鑰類型

| 類型                   | 用途                                                       |
| -------------------- | -------------------------------------------------------- |
| LiteLLM              | 系統模型閘道使用的金鑰，AI Studio 透過它呼叫各個模型                          |
| Serper               | 網頁搜尋工具使用的金鑰                                              |
| SkillsMP             | 技能市集搜尋與匯入技能時使用的金鑰                                        |
| Claude Compliance    | 把員工的 Claude 企業版對話匯入對話監控，詳見下方「匯入 Claude 與 ChatGPT 企業版對話」  |
| ChatGPT Compliance   | 把員工的 ChatGPT 企業版對話匯入對話監控，詳見下方「匯入 Claude 與 ChatGPT 企業版對話」 |
| DATASOURCE\_READONLY | GenBI 資料來源的唯讀連線憑證，新增資料來源時由系統自動建立，無法在這個頁面新增               |

## 新增金鑰

<figure><img src="../.gitbook/assets/image (757).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (758).png" alt=""><figcaption></figcaption></figure>

1. 點擊右上角「+」後，會開啟「建立金鑰」設定視窗，請依序完成以下設定：
2. 類型：選擇金鑰類型。
3. 名稱：輸入此 API Key 的識別名稱，建議填寫具體用途（例如：`litellm api key`），以利後續管理。
4. API 金鑰：輸入實際的 API 金鑰內容。
   * 欄位預設為隱藏顯示
   * 可透過右側「眼睛」圖示切換顯示 / 隱藏
5. 確認送出：設定完成後，點擊「建立」以儲存金鑰；若不儲存則可點擊「取消」取消操作。

## 匯入 Claude 與 ChatGPT 企業版對話 <a href="#hui-ru-qi-ye-ban-dui-hua" id="hui-ru-qi-ye-ban-dui-hua"></a>

公司若有訂閱 Claude 企業版或 ChatGPT 企業版，可以在這裡建立對應的金鑰，系統會定時把員工在這些服務上的對話匯入[對話監控](../fen-xi-zhi-nan/dui-hua-jian-kong.md)。例如資安人員想知道有沒有人把客戶資料貼進 ChatGPT，不必再另外登入各家後台，在 AI Studio 就能一起查看與評審。

{% hint style="info" %}
* 只有可以管理系統設定的人員能新增、修改與刪除這類金鑰。
* 金鑰需先向 Claude 或 ChatGPT 企業版的管理員取得。
{% endhint %}

<figure><img src="../.gitbook/assets/create-key-chatgpt-compliance.jpg" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>類型</td><td>選擇「Claude Compliance」或「ChatGPT Compliance」</td></tr><tr><td>2</td><td>API 金鑰</td><td>填入企業版的金鑰。ChatGPT 的金鑰需要有 <code>conversation_message</code> 與 <code>audit_log</code> 的讀取權限</td></tr><tr><td>3</td><td>Workspace ID</td><td>選擇「ChatGPT Compliance」才會出現，填入 ChatGPT 企業版工作區的識別碼（UUID 格式）</td></tr><tr><td>4</td><td>匯入頻率</td><td>多久匯入一次，填寫數字並選擇單位。可設 5 分鐘～7 天，留空時每 10 分鐘匯入一次</td></tr></tbody></table>

1. 點擊右上角 **建立**。
2. 在「類型」選擇 **Claude Compliance** 或 **ChatGPT Compliance**。
3. 輸入名稱與 API 金鑰；ChatGPT 另需填寫 Workspace ID。
4. 視需要設定匯入頻率。
5. 點擊 **建立**。之後系統會依匯入頻率自動匯入，匯入的對話可在對話監控查看，詳見[對話監控 - 雲端匯入的對話](../fen-xi-zhi-nan/dui-hua-jian-kong.md#yun-duan-hui-ru-de-dui-hua)。

> 注意：
>
> * 第一次匯入會補上最近 30 天的對話，之後只匯入新的內容。
> * 同一種類型可以建立多把金鑰，各自匯入。
> * 金鑰刪除或到期後會停止匯入，已經匯入的對話會保留。
> * ChatGPT 的金鑰缺少 `audit_log` 權限時，對話仍會匯入，但在 ChatGPT 已刪除的對話不會標示為已刪除。
> * 金鑰的新增、修改與刪除都會留下稽核紀錄。

## 刪除金鑰

<figure><img src="../.gitbook/assets/image (759).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (760).png" alt=""><figcaption></figcaption></figure>

1. 點擊該列最右側的垃圾桶圖示
2. 點選確認後執行刪除動作，該金鑰會立即從清單中移除

### **注意事項**

* **刪除後的金鑰無法復原**
* 若該 API Key 正被系統或流程使用中，刪除後可能導致相關功能無法正常運作
* 建議在刪除前，先確認該金鑰已不再被任何服務或流程引用

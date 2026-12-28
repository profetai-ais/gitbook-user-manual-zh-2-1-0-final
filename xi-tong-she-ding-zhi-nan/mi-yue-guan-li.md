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

公司若有訂閱 Claude 企業版或 ChatGPT 企業版，可以在這裡建立對應的金鑰，系統會定時把員工在這些服務上的對話匯入[對話監控](../fen-xi-zhi-nan/dui-hua-jian-kong.md)，員工不用做任何設定。例如資安人員想知道有沒有人把客戶資料貼進 ChatGPT，不必再另外登入各家後台，在 AI Studio 就能一起查看與評審。

{% hint style="info" %}
* 只有可以管理系統設定的人員能新增與刪除這類金鑰。
* 建立前，需要先請公司的 Claude 或 ChatGPT 管理員取得企業版的金鑰，做法見下方兩節。
{% endhint %}

### 取得 Claude 企業版的金鑰 <a href="#qu-de-claude-jin-yao" id="qu-de-claude-jin-yao"></a>

由公司的 Claude 管理員在 claude.ai 操作，可以自己啟用，不需要另外請 Anthropic 開通。

1. 由 Primary owner 登入 claude.ai，到 **Organization settings → API** 啟用 Compliance API。
2. 由 Primary owner 或 Organization owner 在同一頁的 **Keys** 點擊 **Create key**。
3. 權限勾選 `read:compliance_user_data`，系統用它讀取對話內容。不要勾選 `delete:compliance_user_data`，系統用不到。
4. 複製金鑰。金鑰開頭是 `sk-ant-api01-`，只會顯示一次。

> 注意：
>
> * 看不到 API 頁，或沒有 compliance 權限可以勾選時，代表帳號的角色不符，或還沒完成步驟 1。
> * 權限在建立後不能修改，要改就重新建立一把。
> * 在 Claude Console（platform.claude.com）建立的金鑰讀不到對話，不能使用。
> * 公司的 Claude 有設定 IP allowlist（限制連線來源）時，要把 AI Studio 主機的對外 IP 加進清單，否則金鑰正確也無法匯入。
> * 一把金鑰只涵蓋一個組織，有多個組織時請各建一把。公司有加入 Anthropic 的 Centralized Management 時，改由母組織的 owner 到 admin.claude.com 的 API keys 頁啟用並建立，一把就能涵蓋所有子組織。

Claude 的畫面可能改版，最新步驟請參照官方說明：[Compliance API 的啟用與金鑰](https://platform.claude.com/docs/en/manage-claude/compliance-api-access)、[IP allowlist](https://platform.claude.com/docs/en/manage-claude/ip-allowlist)。

### 取得 ChatGPT 企業版的金鑰與 Workspace ID <a href="#qu-de-chatgpt-jin-yao" id="qu-de-chatgpt-jin-yao"></a>

由 ChatGPT workspace 的 **Owner** 操作。Admin 無法開放讀取對話內容的權限。

1. 登入 admin.openai.com，選擇 workspace。
2. 到 **Credentials → Admin keys**，點擊 **Create new admin key**。
3. 填寫名稱並選擇到期時間。
4. 權限選擇 **Custom**，再把以下項目設為讀取（Read）。不要選擇 **All**，那會開放全部的管理權限。
   * **對話內容（Conversation messages）**：必要。
   * **稽核紀錄（audit log）類別**：建議，畫面上的名稱可能略有不同。系統靠它得知員工在 ChatGPT 刪除了哪些對話，之後就不再匯入那些對話的新內容。
5. 點擊 **Submit**，複製金鑰。金鑰只會顯示一次。
6. 在 ChatGPT 點擊個人圖示，到 **Workspace settings → General** 複製 Workspace ID。點擊 **Workspace settings** 後如果直接跳到 admin.openai.com，一樣在 **General** 頁複製。Workspace ID 是 UUID 格式（例如 `123e4567-e89b-12d3-a456-426614174000`）；`org-` 開頭的是組織識別碼，不能使用。

> 注意：
>
> * 一把金鑰只涵蓋一個 workspace，有多個 workspace 時請各建一把。
> * 在 OpenAI API 平台（platform.openai.com）建立的 Admin key 管不到 ChatGPT workspace，不能使用。
> * 到期時間建立後不能修改，請在到期前更換金鑰，做法見下方「更換金鑰」。
> * 建立金鑰的 Owner 離職、停用或失去權限時，金鑰也可能失效，人員異動前請先更換。
> * 找不到「Admin keys」時，可能是方案或開放進度不同，請洽 OpenAI 的業務窗口。

ChatGPT 的畫面可能改版，最新步驟請參照官方說明：[建立 Admin key](https://help.openai.com/articles/20001407)、[適用方案](https://help.openai.com/en/articles/9261474-openai-compliance-platform-for-enterprise-and-edu-customers)、[Workspace settings](https://help.openai.com/en/articles/8411955-managing-workspace-settings-in-chatgpt)。

### 在 AI Studio 建立金鑰 <a href="#jian-li-qi-ye-ban-jin-yao" id="jian-li-qi-ye-ban-jin-yao"></a>

{% hint style="warning" %}
**待補圖**（重拍下圖）：系統設定 → 金鑰 → 建立，類型選「Claude Compliance」，標註 1「類型」、2「API 金鑰」、4「匯入頻率」、5「回補天數」；3「Workspace ID」要另外選「ChatGPT Compliance」才看得到
{% endhint %}

<figure><img src="../.gitbook/assets/create-key-chatgpt-compliance.jpg" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>類型</td><td>選擇「Claude Compliance」或「ChatGPT Compliance」</td></tr><tr><td>2</td><td>API 金鑰</td><td>貼上前面取得的企業版金鑰</td></tr><tr><td>3</td><td>Workspace ID</td><td>選擇「ChatGPT Compliance」才會出現，必填，填入 ChatGPT 企業版 workspace 的識別碼（UUID 格式）</td></tr><tr><td>4</td><td>匯入頻率</td><td>多久匯入一次，填寫數字並選擇單位。可設 5 分鐘～7 天，留空時每 10 分鐘匯入一次</td></tr><tr><td>5</td><td>回補天數</td><td>第一次匯入時，要往回匯入幾天內的對話。Claude 可設 1～90 天，預設 30 天，建立後無法修改；ChatGPT 固定為 30 天，因為 ChatGPT 的日誌只保留 30 天</td></tr></tbody></table>

1. 點擊右上角 **建立**。
2. 在「類型」選擇 **Claude Compliance** 或 **ChatGPT Compliance**。
3. 輸入名稱與 API 金鑰；ChatGPT 另需填寫 Workspace ID。
4. 類型是 Claude Compliance 時，視需要修改回補天數。
5. 視需要設定匯入頻率。
6. 點擊 **建立**。大約 1 分鐘內會開始第一次匯入，匯入的對話可在對話監控查看，詳見[對話監控 - 雲端匯入的對話](../fen-xi-zhi-nan/dui-hua-jian-kong.md#yun-duan-hui-ru-de-dui-hua)。

> 注意：
>
> * 金鑰建立後不能修改。要改任何欄位，請刪除後重新建立，做法見下方「更換金鑰」。
> * 同一種類型可以建立多把金鑰，各自匯入，例如公司有兩個 ChatGPT workspace 時各建一把。同一個組織或 workspace 請只建立一把，重複建立會讓相同的對話匯入兩次。
> * 金鑰的新增與刪除都會留下稽核紀錄。

### 會匯入哪些對話 <a href="#hui-ru-fan-wei" id="hui-ru-fan-wei"></a>

| 項目    | Claude 企業版                                  | ChatGPT 企業版                         |
| ----- | ------------------------------------------- | ----------------------------------- |
| 第一次匯入 | 「回補天數」內有更新的對話，包含對話中更早的訊息                    | 最近 30 天內開始的對話。更早開始的對話，即使最近還在使用也不會匯入 |
| 不會匯入  | Cowork、Claude Code 的工作階段，以及新版 Projects 裡的對話 | —                                   |
| 無法取得  | 超過公司在 Claude 設定的保留期限，或匯入前已刪除的對話             | 匯入停止超過 30 天時，中間缺少的對話無法補回            |

* **附件**：只匯入檔名，不包含檔案內容。
* **匯入時間**：第一次匯入之後，會對齊固定的時刻，不是從建立金鑰的時間起算。例如匯入頻率設為 1 天時，會在每天早上 8 點（台灣時間）匯入。
* **對話很多時**：第一次匯入的對話很多時，系統會自動分批接續，直到匯完為止，不用等到下一次匯入時間。
* **對應員工**：系統用 email 對應員工，Claude 或 ChatGPT 的 email 要和 Portal 使用者的 email 相同。對不到的對話仍會匯入，「建立者」顯示「-」，可以在對話監控的篩選器用「使用者身分」選擇「只看未知使用者」找出來。
* **員工刪除對話**：已經匯入的對話會保留，畫面上不會標示已刪除。

{% hint style="info" %}
對話風險審核的送審方式設為「每則對話結束後自動檢查」時，只會自動檢查開始匯入之後的新提問；開始匯入之前的舊對話不會自動送審，也不會消耗模型額度。需要檢查舊對話時，請到[對話監控](../fen-xi-zhi-nan/dui-hua-jian-kong.md#dui-hua-feng-xian-shen-he)手動送審。送審方式的設定詳見[配置 - 對話掃描](pei-zhi.md#dui-hua-feng-xian-guan-li)。
{% endhint %}

### 更換金鑰 <a href="#geng-huan-qi-ye-ban-jin-yao" id="geng-huan-qi-ye-ban-jin-yao"></a>

清單上的「到期日」由系統自動帶入，不是 Claude 或 ChatGPT 那邊的到期日。請自行記下企業版金鑰的到期日，提前更換：

1. 在 Claude 或 ChatGPT 建立新的金鑰。
2. 在 AI Studio 的「金鑰」頁**先刪除舊的金鑰**。
3. 用新的金鑰建立一把。系統會接著原本的紀錄匯入，已經匯入的對話不會重複。

> 注意：
>
> * 順序不能反過來。舊的金鑰還在時就建立新的，回補天數內的對話會重複匯入。
> * 同一種類型有多把金鑰要更換時，請刪除一把、建立一把，等開始匯入後再換下一把。
> * 重新建立後，可能要等到下一次匯入時間才會開始，匯入頻率設得越長，等待時間可能越久。
> * 金鑰刪除或到期後會停止匯入，已經匯入的對話會保留。

## 刪除金鑰

<figure><img src="../.gitbook/assets/image (759).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (760).png" alt=""><figcaption></figcaption></figure>

1. 點擊該列最右側的垃圾桶圖示
2. 點選確認後執行刪除動作，該金鑰會立即從清單中移除

### **注意事項**

* **刪除後的金鑰無法復原**
* 若該 API Key 正被系統或流程使用中，刪除後可能導致相關功能無法正常運作
* 建議在刪除前，先確認該金鑰已不再被任何服務或流程引用

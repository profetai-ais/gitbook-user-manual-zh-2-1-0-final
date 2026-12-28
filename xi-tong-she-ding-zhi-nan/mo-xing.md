---
description: >-
  AI Studio 可讓 IT 人員串聯外部訂閱的大語言模型（LLM）服務，如 ChatGPT 或是
  Gemini，或是設定串接在自有算力上部署的地端大語言模型。
---

# ModelHub

ModelHub 頁面用於新增及管理 AI Studio 可使用的模型，包含模型供應商、連線憑證、模型類型、成本與詞元（Token）限制、支援功能，以及模型使用權限。也可以在這裡建立 Routing，讓系統依問題的難易度自動挑選模型。

進入路徑：**系統設定 > ModelHub**

## 模型清單 <a href="#mo-xing-qing-dan" id="mo-xing-qing-dan"></a>

模型清單包含下列欄位：

| 欄位   | 說明                                                              |
| ---- | --------------------------------------------------------------- |
| 啟用狀態 | 顯示模型目前是否已啟用。綠色圓點代表模型已啟用。                                        |
| 名稱   | 模型在 AI Studio 中顯示的名稱。點選名稱可進入模型詳細設定。名稱旁有「系統」標籤的是系統模型，詳見下方「系統模型」。 |
| 建立者  | 建立此模型的使用者。                                                      |
| 修改日期 | 模型最近一次修改的日期。                                                    |
| 標籤   | 顯示模型支援的功能類型。                                                    |

每筆模型資料右側提供「編輯」及「刪除」操作。

### 共用操作 <a href="#gong-yong-cao-zuo" id="gong-yong-cao-zuo"></a>

* **搜尋**：依模型名稱查找資料。
* **建立**：點擊後可選擇「模型」或「Routing」。「模型」用來新增模型及連線資訊，「Routing」詳見下方「[Routing：依難易度自動挑選模型](mo-xing.md#routing)」。
* **欄位設定**：選擇要顯示或隱藏的欄位，也可固定欄位位置。
* **重新整理**：重新載入模型清單。
* **篩選**：依啟用狀態、名稱、建立者、修改日期、模型供應商或標籤篩選模型。
* **每頁筆數**：調整單頁顯示的模型數量。
* **分頁切換**：前往第一頁、上一頁、下一頁或最後一頁。

### 系統模型 <a href="#xi-tong-mo-xing" id="xi-tong-mo-xing"></a>

Portal 管理員可以把重要的模型標記為系統模型，避免被其他管理員改到。例如全公司共用的主力模型，標記後就只有 Portal 管理員能修改它的金鑰與權限。

1. 將滑鼠移到模型列上，點擊 **編輯**。
2. 在視窗最下方開啟 **系統模型**。只有 Portal 管理員看得到這個開關。
3. 儲存後，清單的名稱旁會顯示「系統」標籤。

> 注意：
>
> * 對其他管理員來說，系統模型那一列會淡化，無法勾選、編輯、刪除或進入詳細設定，但仍可以查看「使用中的 Agent」。
> * 標記不影響使用，有使用權限的人仍可以在 Agent 等地方選用這個模型。

## 建立模型 <a href="#jian-li-mo-xing" id="jian-li-mo-xing"></a>

<figure><img src="../.gitbook/assets/image (381).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (382).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (383).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (384).png" alt=""><figcaption></figcaption></figure>

1. 按下「建立」，選擇「模型」。
2. 輸入模型名稱。
3. 選擇模型供應商。
4. 選擇或輸入基礎模型。
5. 選擇模型支援的標籤。
6. 填寫該模型供應商所需的模型憑證與連線資訊。
7. 視需要展開「進階設定」，調整成本、詞元限制、模型功能及思考程度。
8. 按下「測試」，確認目前的憑證與連線設定可正常使用。
9. 測試完成後，按下「建立」儲存模型；若不儲存，按下「取消」。

標示星號（\*）的欄位為必填欄位。完成必要資料前，「建立」按鈕會維持停用狀態。

{% hint style="warning" %}
API 金鑰、AWS 憑證及服務帳戶憑證均屬敏感資訊，請勿放入操作截圖、公開文件或提供給不相關的使用者。
{% endhint %}

## 模型供應商 <a href="#mo-xing-gong-ying-shang" id="mo-xing-gong-ying-shang"></a>

目前可選擇的模型供應商包含：

* OpenAI
* Azure
* Google
* Ollama
* Claude
* AWS Bedrock
* Google Vertex AI
* DeepSeek
* Mistral AI
* Cohere
* OpenRouter
* MixRoute
* NVIDIA NIM
* GLM
* MiniMax
* Qwen
* vLLM

選擇不同模型供應商後，系統會顯示對應的憑證與連線欄位。

### 常見欄位 <a href="#chang-jian-lan-wei" id="chang-jian-lan-wei"></a>

| 欄位       | 說明                                       |
| -------- | ---------------------------------------- |
| 基礎模型     | 用於帶入預設成本、詞元限制、可用功能及思考程度選項；不代表實際呼叫的模型。    |
| 模型       | 實際傳送給模型供應商的模型名稱或識別碼。選擇基礎模型後會自動帶入，仍可自行修改。 |
| 標籤       | 設定模型可以提供的功能類型。                           |
| API 金鑰   | 連接模型服務所需的 API 金鑰。                        |
| API 基礎網址 | 模型服務的 API 位址。                            |
| 組織       | OpenAI 的組織識別資訊；未使用組織設定時可留空。              |
| API 版本   | Azure 模型服務使用的 API 版本。                    |

部分模型供應商需要額外資訊：

* **AWS Bedrock**：可設定 Bedrock API 金鑰、AWS 存取金鑰識別碼、AWS 私密存取金鑰、AWS 區域及 AWS 工作階段權杖。
* **Google Vertex AI**：需設定 GCP 專案識別碼、Vertex 位置及服務帳戶憑證。
* **Ollama**：主要設定 API 基礎網址；API 金鑰可依實際服務環境填寫。

> 注意：欄位名稱旁有說明按鈕（ⓘ 圖示）時，將滑鼠移上去可以查看填寫說明。gpt-6 等模型在「呼叫協定」需選擇 Responses；選成 Chat Completions 時，欄位下方會出現警告，Agent 使用工具時會失敗。

### 模型供應商圖示 <a href="#mo-xing-gong-ying-shang-tu-shi" id="mo-xing-gong-ying-shang-tu-shi"></a>

模型清單中的圖示會依建立或編輯模型時選擇的模型供應商顯示。

<figure><img src="../.gitbook/assets/image (415).png" alt="" width="561"><figcaption></figcaption></figure>

若圖示與實際串接來源不同，請進入模型詳細設定，確認模型供應商是否選擇正確。模型實際呼叫仍會依 API 基礎網址、API 金鑰及相關連線參數執行。

## 模型標籤 <a href="#mo-xing-biao-qian" id="mo-xing-biao-qian"></a>

模型標籤用於表示模型可以執行的工作類型。同一模型可設定多個標籤。

| 中文標籤   | 系統標籤                  | 用途             |
| ------ | --------------------- | -------------- |
| 語音生成   | `Audio Speech`        | 產生語音內容。        |
| 音訊轉錄   | `Audio Transcription` | 將音訊轉換為文字。      |
| 對話     | `Chat`                | 執行一般對話與問答。     |
| 文字補全   | `Completion`          | 根據輸入內容產生文字補全。  |
| 向量嵌入   | `Embedding`           | 將文字轉換為向量。      |
| 圖片編輯   | `Image Edit`          | 編輯既有圖片。        |
| 圖片生成   | `Image Generation`    | 產生圖片。          |
| 內容安全   | `Moderation`          | 執行內容安全檢查。      |
| 光學字元辨識 | `OCR`                 | 辨識圖片或文件中的文字。   |
| 即時互動   | `Realtime`            | 支援即時互動。        |
| 重新排序   | `Rerank`              | 重新排序搜尋或檢索結果。   |
| 回應介面   | `Responses`           | 使用回應介面類型的模型服務。 |
| 搜尋     | `Search`              | 執行搜尋任務。        |
| 向量儲存   | `Vector Store`        | 支援向量資料庫相關操作。   |
| 影片生成   | `Video Generation`    | 產生影片。          |

請依模型實際支援的功能選擇標籤，以免模型被用於不支援的工作。

## 判斷模型 <a href="#pan-duan-mo-xing" id="pan-duan-mo-xing"></a>

判斷模型不負責對話，而是在系統需要「做選擇」時快速給出判斷，例如挑出這次要搜尋的知識庫數據集、判斷查詢要走語意搜尋還是表格計算、篩檢技能附件、處理記憶，或檢查內容有沒有違反護欄規則。建立後，可以在下列地方選擇它：

* 「配置」中名稱含「判斷」的項目，詳見[配置](pei-zhi.md)。
* 護欄的「LLM 評估模型」，包含 Agent 的護欄、工作流程的護欄節點，以及「配置」的系統護欄，詳見[聊天 Agent - 護欄](../agent-zhi-nan/liao-tian-agent.md#hu-lan)。
* 知識庫的「重新排序模型」，以及「配置」的「預設重排序模型」，詳見[知識庫參數說明](../zhi-shi-ku-zhi-nan/zhi-shi-ku-can-shu-shuo-ming.md)。
* Routing 的「判斷模型」，用來判斷問題的難易度，詳見下方「[Routing：依難易度自動挑選模型](mo-xing.md#routing)」。

### 建立判斷模型 <a href="#jian-li-pan-duan-mo-xing" id="jian-li-pan-duan-mo-xing"></a>

![建立判斷模型：模式與決策 API](../.gitbook/assets/27-model-decision-api.png)

1. 按下「建立」，選擇「模型」，再選擇模型供應商。目前 OpenAI、MixRoute 與 vLLM 可以建立判斷模型。
2. 在「模式」選擇「decision」。
3. 在「決策 API」選擇呼叫方式（見下表）。
4. 其餘欄位與一般模型相同，完成後按下「測試」，再按下「建立」。

| 決策 API    | 說明                                                            |
| --------- | ------------------------------------------------------------- |
| JEV       | 供應商為 MixRoute 時的預設選項，OpenAI 也可以選                              |
| OpenAI    | 供應商為 OpenAI 時的預設選項，MixRoute 也可以選                              |
| Gemini    | 只有 MixRoute 提供，需搭配 gemini-decision 模型                         |
| SystemOne | 供應商為 vLLM 時唯一的選項，用來串接自己架設的 SystemOne 判斷服務。服務不需要金鑰時，API 金鑰可以留空 |

> 注意：
>
> * JEV、OpenAI 與 Gemini 的模型互不通用，例如 jev-latest 打 OpenAI 端點會回 503，決策 API 須與模型一起選擇。
> * 使用判斷模型時，使用者的問題或相關內容（例如知識庫段落、數據集名稱與描述）會送到判斷服務，選用前請確認符合資料管理政策。

## Routing：依難易度自動挑選模型 <a href="#routing" id="routing"></a>

Routing 把多個模型組成一個選項。使用者送出問題後，系統先判斷難易度，再交給對應等級的模型回答。例如「幫我把這句話翻成英文」用便宜、回應快的模型就夠，「比較三份合約的賠償條款」則交給能力較強的模型，在品質與費用之間取得平衡，使用者不必自己換模型。

### 建立 Routing <a href="#jian-li-routing" id="jian-li-routing"></a>

{% hint style="warning" %}
**待補圖**（重拍下圖）：系統設定 → ModelHub → 建立 → Routing，三級模型都先選好，讓下方的價格與 Token 數顯示出來，標註 1「名稱」、2「路由方式」、3「判斷模型」、4「任務執行中再判斷一次」、5「分級模型」
{% endhint %}

<figure><img src="../.gitbook/assets/create-routing.jpg" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>名稱</td><td>必填，最多 60 個字。使用者選擇模型時會看到這個名稱</td></tr><tr><td>2</td><td>路由方式</td><td>目前提供「依難易度」</td></tr><tr><td>3</td><td>判斷模型</td><td>必填，用來判斷問題難易度的模型，可以選擇對話模型或判斷模型。點擊右側齒輪可以調整參數與「難易度提示詞」</td></tr><tr><td>4</td><td>任務執行中再判斷一次</td><td>預設關閉，每則問題只判斷一次，整個任務用同一級模型。開啟後，任務執行中會再評估一次難易度，必要時換級；回應稍慢，費用略增</td></tr><tr><td>5</td><td>分級模型</td><td>必填，分別選擇「簡單」「中等」「困難」要用的模型。只能選已啟用、且有權限的對話模型，三級可以選同一個。點擊各級右側齒輪可以調整該級的模型參數。選好後，下方會顯示該模型的輸入、輸出價格與最大 Token 數</td></tr></tbody></table>

1. 點擊右上角 **建立**，選擇 **Routing**。
2. 輸入名稱。
3. 選擇判斷模型，並依需要開啟「任務執行中再判斷一次」。
4. 選擇簡單、中等、困難三級的模型。
5. 點擊 **建立**。

建立後，點擊清單中的 Routing 名稱，可以在「一般設定」修改內容，或用「啟用」開關暫停使用。

> 注意：
>
> * 判斷模型選擇非地端模型時，對話內容會被送到外部服務評估難易度，選用前請確認符合資料管理政策。
> * 「難易度提示詞」留空時，使用系統預設的判斷標準；填寫後只套用這個 Routing。
> * Routing 沒有連線測試，也不能設為備援模型。

### 在 Agent 使用 Routing <a href="#zai-agent-shi-yong-routing" id="zai-agent-shi-yong-routing"></a>

在聊天 Agent 的對話模型選單中選擇 Routing 即可，詳見[聊天 Agent](../agent-zhi-nan/liao-tian-agent.md)。選用後，回答模型與參數都由 Routing 決定，不用在 Agent 調整。

* **哪些地方不能選**：工作流程 Agent、知識庫與「配置」的各項模型設定不能使用 Routing。
* **選單中看不到或不能選**：Routing 要已啟用，而且至少有一級模型可用，才會列出；使用者也要有其中至少一級模型的使用權限才能選擇。
* **查看這次用了哪個模型**：Agent 的執行過程會出現「Routing 判斷」步驟，顯示判定的等級與使用的模型。任務執行中換級時，會提示「已依難易度改用困難等級的模型 …」。
* **費用**：判斷難易度也會產生用量，與回答一樣計入對話者的配額。
* **圖片與語音**：回答的模型讀得懂附件時直接給原檔，讀不懂時先轉成文字再讀取。

### 模型無法使用時 <a href="#mo-xing-wu-fa-shi-yong-shi" id="mo-xing-wu-fa-shi-yong-shi"></a>

判斷或分級模型出問題時，系統會自動改用其他等級，對話不會因此中斷：

| 狀況                     | 系統行為                               |
| ---------------------- | ---------------------------------- |
| 判斷失敗、逾時，或判斷模型無法使用      | 使用「中等」的模型                          |
| 某一級的模型已停用、不存在，或使用者沒有權限 | 改用相鄰等級：簡單改用中等；中等先改用困難，再改用簡單；困難改用中等 |
| 三級都不能用，或 Routing 已停用   | 改用系統預設模型                           |

ModelHub 清單會在有問題的 Routing 旁顯示「有等級異常」，將滑鼠移上去可以看到是哪一級的模型已停用或不存在，請進入 Routing 改選其他模型。顯示「無法確認等級狀態」時，代表暫時查不到，重新載入即可。

## 進階設定 <a href="#jin-jie-she-ding" id="jin-jie-she-ding"></a>

### 自訂費用與限制 <a href="#zi-ding-fei-yong-yu-xian-zhi" id="zi-ding-fei-yong-yu-xian-zhi"></a>

啟用「自訂費用與限制」後，可覆寫系統內建的模型資訊。

| 欄位              | 說明                                                 |
| --------------- | -------------------------------------------------- |
| 輸入費用（每百萬 Token） | 每一百萬個輸入 Token 的費用。                                 |
| 輸出費用（每百萬 Token） | 每一百萬個輸出 Token 的費用。                                 |
| 輸出最大 Token 數    | 模型單次回答最多可以輸出的 Token 數量。                            |
| 輸入費用（USD / 每分鐘） | 只有音訊轉錄模型會出現，取代上面的 Token 費用欄位。轉錄時依音訊時長計費，並計入使用者的配額。 |

若未啟用，系統會使用模型資訊中原有的費用及 Token 上限。

> 注意：音訊轉錄模型的模型資訊只有 Token 單價、又沒有自訂每分鐘費用時，仍可以轉錄，但不會計費，也不會扣配額。想管控轉錄費用時，請填寫每分鐘費用。

### 輸入最大 Token 數

模型一次能讀取的長度上限。系統偵測得到時，會直接顯示「偵測到輸入最大 Token 數」與數值，不需要填寫。

系統偵測不到，模型資訊裡也查不到時，畫面會提醒「偵測不到這個模型可讀的長度，價格表也查不到。請填寫「輸入最大 Token 數」，否則 MCP 大型回傳會改用固定門檻轉存。」，請依模型的規格填寫。

> 注意：模型的輸入和輸出共用長度時（例如 vLLM 的 `--max-model-len`），直接填總長，系統會自動扣掉保留給回答的長度。

### 可用功能 <a href="#ke-yong-gong-neng" id="ke-yong-gong-neng"></a>

啟用「可用功能」後，可指定模型是否支援特定能力，例如：

* **圖片理解**：模型能不能讀取圖片。
* **文件讀取方式**：決定 PDF、Word、PPT 要怎麼交給模型，詳見下表。

若未啟用自訂功能，系統會沿用模型資訊中的預設支援狀態。

| 文件讀取方式        | 說明                                                   |
| ------------- | ---------------------------------------------------- |
| 轉成圖片或文字再讀取    | 系統先轉換文件再交給模型。模型支援圖片理解時會收到每一頁的圖片，不支援時只收到文字            |
| 轉成 PDF 直接交給模型 | 把整份 PDF 交給模型，Word 與 PPT 會先轉成 PDF。模型不支援讀取 PDF 時，回答會失敗 |

> 注意：這個設定不影響使用者能不能上傳文件，只影響模型怎麼讀取。

### 思考程度 <a href="#si-kao-cheng-du" id="si-kao-cheng-du"></a>

思考程度（Reasoning Effort）用於設定模型可提供的思考等級。是否顯示此設定，以及可用的思考程度，皆會依所選的「基礎模型」而不同；若基礎模型本身不支援思考程度，進階設定中便不會顯示相關選項。

<figure><img src="../.gitbook/assets/modelhub-reasoning-default-pin.png" alt=""><figcaption></figcaption></figure>

1. 啟用「可用功能」，自訂模型的功能設定。
2. 將「思考參數」設定為「支援」。
3. 在「思考程度」清單中，用開關啟用要提供給使用者的選項；拖曳列首的把手可以調整顯示順序。
4. 要指定使用者端預選的選項時，點擊該列最右側的圖釘「設為預設」，該列會標示「預設」。再點一次即可取消。

畫面中的 Minimal、Low、Medium、High 僅為此基礎模型的範例。切換其他基礎模型後，系統會改為顯示該模型支援的思考程度。

> 注意：
>
> * 沒有指定預設時，使用者端會預選 Low；沒有 Low 時，預選思考最短、但仍會思考的選項。
> * 停用的選項不能設為預設，滑鼠移到圖釘上會提示「啟用此選項後才能設為預設。」。停用目前的預設選項時，預設會一併取消。
> * 編輯既有模型時，選項旁會顯示「已被使用：N」。停用有 Agent 正在使用的選項前會先確認，停用後這些 Agent 將不再帶思考參數。
> * 把所有選項都關掉時，「思考參數」會自動改回「不支援」。

{% hint style="info" %}
1. 「基礎模型」只用於帶入預設成本、詞元限制、可用功能與思考程度選項，不會決定實際呼叫的模型。實際使用的模型以「模型」欄位內容為準。
2. 雲端模型若已有完整的模型資訊，通常可沿用系統預設值；只有在自架模型、特殊報價或模型資訊不完整時，才需要自行覆寫。
{% endhint %}

### 回應文字轉換

<figure><img src="../.gitbook/assets/modelhub-text-conversion (1).jpg" alt=""><figcaption></figcaption></figure>

有些模型即使用繁體中文提問，回覆也會夾雜簡體字或其他地區的用詞。選擇轉換後，系統會把回覆轉成台灣繁體再顯示。只有對話模型有這個設定。

| 選項            | 說明                |
| ------------- | ----------------- |
| 不轉換（保留模型原文）   | 預設值，直接顯示模型的回覆     |
| 轉為台灣繁體（字形）    | 只把簡體字轉成繁體字，用詞不變   |
| 轉為台灣繁體（字形＋用詞） | 除了字形，也會把用詞換成台灣的說法 |

* 只轉換文字的寫法，不會刪減內容，也不影響護欄設定。
* 回答逐字顯示時，文字會稍晚幾個字出現。
* 有設定轉換的模型，在 ModelHub 清單會標示「台灣繁體」。
* 系統升級到 v2.1.0 時，既有的 Qwen4 對話模型會自動設為「轉為台灣繁體（字形）」。

## 編輯模型 <a href="#bian-ji-mo-xing" id="bian-ji-mo-xing"></a>

<figure><img src="../.gitbook/assets/image (778).png" alt=""><figcaption></figcaption></figure>

點選模型名稱，可進入模型的詳細設定頁面。資料列右側亦提供「編輯」及「刪除」操作。

「一般」分頁可修改：

* 啟用狀態
* 模型名稱
* 模型供應商
* 基礎模型
* 模型標籤
* 模型憑證
* 進階設定

完成修改後，可先按下「測試」確認連線，再按下「儲存」套用變更。若不保留本次修改，按下「取消」。「一般」分頁有尚未儲存的修改時，切換分頁或返回清單前會先詢問是否儲存，詳見[AI Studio 介面基礎介紹 - 離開前確認未儲存的變更](../ru-men-zhi-nan/ji-chu-jie-mian-jie-shao.md#li-kai-qian-que-ren-wei-chu-cun-de-bian-geng)。

停用模型後，模型仍會保留在清單中，但不會作為已啟用模型提供使用。

對話模型的詳細設定頁另有「整合」分頁，可以把模型開放給 Claude Code 等開發工具使用，詳見下方「[整合：讓開發工具使用模型](mo-xing.md#zheng-he-rang-kai-fa-gong-ju-shi-yong-mo-xing)」。

{% hint style="warning" %}
若模型已被 Agent、知識庫、配置設定或其他功能使用，修改模型供應商、基礎模型或標籤可能影響既有功能。修改後請執行連線測試，並確認相關功能仍可正常運作。
{% endhint %}

## 連線測試 <a href="#lian-xian-ce-shi" id="lian-xian-ce-shi"></a>

<figure><img src="../.gitbook/assets/image (779).png" alt=""><figcaption></figcaption></figure>

建立或修改模型時，可按下「測試」確認模型是否能正常呼叫。

若測試失敗，請依序確認：

1. 模型供應商是否正確。
2. 基礎模型名稱或識別碼是否正確。
3. API 基礎網址是否正確。
4. API 金鑰或其他憑證是否有效。
5. Azure API 版本、AWS 區域或 Vertex 位置等模型供應商專用欄位是否正確。
6. 模型服務是否允許目前環境連線。

## 整合：讓開發工具使用模型 <a href="#zheng-he-rang-kai-fa-gong-ju-shi-yong-mo-xing" id="zheng-he-rang-kai-fa-gong-ju-shi-yong-mo-xing"></a>

對話模型可以開放給 Claude Code、Codex 等開發工具使用。管理員在模型的「整合」分頁建立模型 API 金鑰，開發工具拿這支金鑰呼叫 AI Studio 上的模型，AI Studio 會驗證金鑰，並記錄每次呼叫的用量與費用。例如讓研發部門的 Claude Code 統一使用公司在 AI Studio 上架的模型，不必每個人各自申請原廠的金鑰，管理員也能在同一個地方看用量、設定費用上限。

畫面提供 Claude Code 與 Codex 的設定方式，也可以用 curl 或 Python 直接呼叫；環境有開放時，另提供 Qwen Code。各工具的設定片段列在下方「[接入方法](mo-xing.md#jie-ru-fang-fa)」。

{% hint style="info" %}
* 對話模型才有「整合」分頁；環境有開放時，向量嵌入模型也會有。只有這個模型的管理員看得到。
* 系統管理員需先在 **系統設定 → 配置 → 系統設定** 的「模型閘道」開啟「啟用模型閘道」（預設開啟），詳見[配置 - 模型閘道](pei-zhi.md#mo-xing-zha-dao)。
{% endhint %}

「整合」分頁有「模型 API」「用量」「紀錄」三個子分頁。

### 模型 API <a href="#mo-xing-api" id="mo-xing-api"></a>

<figure><img src="../.gitbook/assets/model-api.png" alt="模型 API 金鑰管理"><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>端點</td><td>開發工具要連線的網址，可直接複製</td></tr><tr><td>2</td><td>接入方法</td><td>顯示端點、模型別名，以及各開發工具可複製的設定片段，詳見下方「接入方法」。還沒有金鑰時無法點擊</td></tr><tr><td>3</td><td>建立</td><td>建立新的模型 API 金鑰，詳見下方「建立模型 API 金鑰」</td></tr><tr><td>4</td><td>金鑰清單</td><td>列出這個模型的金鑰，包含啟用狀態、名稱、描述、遮罩後的金鑰、用量歸屬、護欄、本期已用 / 上限與最後使用時間。「護欄」欄分「輸入」「輸出」兩行，各顯示「關閉」「生效」或「未生效」。RPM、到期時間、下次重置三欄預設隱藏，可在欄位設定中開啟</td></tr><tr><td>5</td><td>批次啟用／停用</td><td>勾選多支金鑰後，可在工具列一次啟用或停用。勾選的金鑰中有已撤銷的，會先提示「將處理 N 筆，略過 M 筆已撤銷的金鑰」</td></tr></tbody></table>

將滑鼠移到金鑰列上，可以使用以下操作；已撤銷的金鑰只剩「用量」：

| 操作 | 說明                                                             |
| -- | -------------------------------------------------------------- |
| 用量 | 查看這支金鑰的請求數、錯誤率、Token、費用與每日趨勢。可選「最近 7 天」「最近 30 天」（預設）、「本月」或「自訂」 |
| 編輯 | 修改金鑰設定，也可以用最上方的「啟用」暫停或恢復這支金鑰                                   |
| 重置 | 產生新的金鑰。舊金鑰會立即失效，仍在使用它的呼叫都會失敗，直到換成新金鑰；新金鑰只會顯示一次                 |
| 撤銷 | 金鑰立即失效，而且無法恢復；使用紀錄會保留                                          |

畫面上會用一行文字顯示系統護欄目前的狀態，例如「系統護欄：輸入與輸出都已生效。」、「系統護欄：只有輸入已生效。」、「系統護欄：只有輸出已生效。」或「系統護欄：未生效。」。

> 注意：顯示「未生效」時，即使金鑰開啟了護欄，內容也不會經過檢查。請系統管理員到 **系統設定 → 配置 → Agent** 的「系統護欄」調整規則。

### 建立模型 API 金鑰 <a href="#jian-li-mo-xing-api-jin-yue" id="jian-li-mo-xing-api-jin-yue"></a>

<figure><img src="../.gitbook/assets/create-model-api-key.png" alt="建立模型 API 金鑰設定"><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/model-api-key-result.png" alt="模型 API 金鑰建立結果（敏感值已遮蔽）"><figcaption></figcaption></figure>

1. 在「模型 API」點擊「建立」。
2. 在「建立模型 API 金鑰」視窗填寫名稱與描述、選擇用量歸屬，並依需要調整護欄與進階設定（欄位見下表）。
3. 點擊「建立」。
4. 視窗會顯示模型別名、端點與 API 金鑰，可以複製或「下載 JSON」。點擊「接入方法」可查看各開發工具的設定方式，片段會直接帶入這支金鑰。

{% hint style="warning" %}
金鑰只會顯示一次，關閉視窗後就無法再查看。請在關閉前複製或下載保存；忘記保存時，只能重置金鑰取得新的金鑰。
{% endhint %}

| 區塊         | 欄位     | 說明                                                              |
| ---------- | ------ | --------------------------------------------------------------- |
| —          | 啟用     | 只在編輯時出現，放在最上方。關閉後這支金鑰無法呼叫，下方欄位會收起                               |
| 基本資訊       | 名稱     | 必填                                                              |
| 基本資訊       | 描述     | 這支金鑰用在哪裡                                                        |
| 用量歸屬       | 用量歸屬   | 必填。「依建立者」用量一律算在建立者；「依使用者」由開發工具帶上使用者的 AIS 帳號，用量算在該使用者，詳見下方「身分上報」 |
| 用量歸屬       | 未上報處理  | 選「依使用者」才出現，設定開發工具沒有帶上使用者時怎麼處理：「沿用系統設定」（預設）、「放行並標為未知使用者」或「要求上報」  |
| 護欄         | 輸入護欄   | 新建金鑰預設開啟。開啟後，每次請求最新一輪的使用者輸入會先經過系統護欄檢查，詳見下方「護欄」                  |
| 護欄         | 輸出護欄   | 預設關閉。開啟後，**模型的回應會整段緩衝、檢查通過才送出，回應沒有逐字出現的效果，長回合要等整段生成完才看得到**      |
| 進階設定（預設收起） | RPM    | 必填，每分鐘最多幾次請求                                                    |
| 進階設定（預設收起） | 到期時間   | 金鑰到期的日期與時間，留空代表不會到期                                             |
| 進階設定（預設收起） | 設定費用上限 | 預設關閉（不限制）。開啟後填「費用上限（USD）」與「重置週期」，詳見下方「費用上限」                     |

編輯金鑰時，進階設定有改過預設值（例如設了到期時間或費用上限）會自動展開。按「建立」或「儲存」時，若收起的進階設定裡有欄位填錯，會自動展開並捲到那個欄位。

> 注意：建立者沒有這個模型的使用權限時，視窗會提示這支金鑰呼叫時會回 403，設定方式見下方常見問題「要在哪裡設定模型的使用權限？」。建立者沒有配額方案時，請求也可能被拒絕。

### 接入方法 <a href="#jie-ru-fang-fa" id="jie-ru-fang-fa"></a>

「接入方法」視窗告訴使用者怎麼把開發工具接到這個模型：

1. 上方的「端點與模型別名」顯示連線網址與模型別名，都可以複製。
2. 在「接入方式」選擇要用的工具。選單分成「開發工具」（Claude Code、Codex）與「直接呼叫 API」（curl、Python）兩組；環境有開放 Chat Completions 時，另有 Qwen Code、curl 的 Chat Completions 與 Python 的 OpenAI SDK。
3. 需要依作業系統區分的片段，在程式碼區塊上方選擇「macOS / Linux (Bash)」或「Windows (PowerShell)」。用 Windows 的電腦開啟時，預設顯示「Windows (PowerShell)」。
4. 複製片段使用。片段開頭 `#` 的英文註解寫了要在哪裡執行、存到哪個檔案，或要先安裝什麼。

* 從金鑰清單開啟時，片段裡的金鑰會顯示成「<你的金鑰>」，請換成建立或重置時保存的金鑰；從建立後的金鑰視窗開啟時，會直接帶入這支金鑰。
* 用量歸屬為「依使用者」的金鑰，還要照視窗下方的「身分上報」設定，詳見下方「[身分上報](mo-xing.md#shen-fen-shang-bao)」。

{% hint style="info" %}
第一次接入前，建議先看過下方常見問題的「要在哪裡設定模型的使用權限？」與「開發工具連線時出現憑證無法驗證的錯誤」，可以避開大部分的連線錯誤。
{% endhint %}

#### 端點與模型別名在哪裡看 <a href="#duan-dian-yu-mo-xing-bie-ming" id="duan-dian-yu-mo-xing-bie-ming"></a>

模型別名是開發工具呼叫時要填的模型名稱，不一定和 ModelHub 清單上的名稱相同，請以畫面上顯示的為準。可以在這兩個地方複製：

* **接入方法視窗**：在「整合 → 模型 API」點擊「接入方法」，最上方的「端點與模型別名」。隨時都可以查看。
* **建立金鑰後的視窗**：和金鑰一起顯示，關閉後可改到「接入方法」視窗查看。

沒有這個模型管理權限的人看不到「整合」分頁，請管理員把端點、模型別名與金鑰一起提供給使用者。

下面列出各工具的片段，方便直接照著設定。使用前，請把這三個地方連同角括號 `< >` 一起換掉，雙引號要保留：

| 片段中的文字   | 換成                 |
| -------- | ------------------ |
| `<端點>`   | 「端點與模型別名」的端點       |
| `<模型別名>` | 「端點與模型別名」的模型別名     |
| `<你的金鑰>` | 建立或重置時保存的模型 API 金鑰 |

> 注意：在終端機或 PowerShell 設定的環境變數，只對目前的視窗有效，關閉視窗後要重新設定。

#### Claude Code <a href="#jie-ru-claude-code" id="jie-ru-claude-code"></a>

在終端機貼上執行，再到同一個視窗執行 `claude`（互動），或 `claude -p "…"`（非互動）。

macOS / Linux (Bash)：

```bash
export ANTHROPIC_BASE_URL="<端點>"
export ANTHROPIC_AUTH_TOKEN="<你的金鑰>"
export ANTHROPIC_MODEL="<模型別名>"
export ANTHROPIC_DEFAULT_FABLE_MODEL="<模型別名>"
export ANTHROPIC_DEFAULT_OPUS_MODEL="<模型別名>"
export ANTHROPIC_DEFAULT_SONNET_MODEL="<模型別名>"
export ANTHROPIC_DEFAULT_HAIKU_MODEL="<模型別名>"
export CLAUDE_CODE_SUBAGENT_MODEL="<模型別名>"
export CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1
export CLAUDE_CODE_GATEWAY_HINT_HEADERS=1
```

Windows (PowerShell)：

```powershell
$env:ANTHROPIC_BASE_URL = "<端點>"
$env:ANTHROPIC_AUTH_TOKEN = "<你的金鑰>"
$env:ANTHROPIC_MODEL = "<模型別名>"
$env:ANTHROPIC_DEFAULT_FABLE_MODEL = "<模型別名>"
$env:ANTHROPIC_DEFAULT_OPUS_MODEL = "<模型別名>"
$env:ANTHROPIC_DEFAULT_SONNET_MODEL = "<模型別名>"
$env:ANTHROPIC_DEFAULT_HAIKU_MODEL = "<模型別名>"
$env:CLAUDE_CODE_SUBAGENT_MODEL = "<模型別名>"
$env:CLAUDE_CODE_SUBAGENT_MODEL_FORCE = "1"
$env:CLAUDE_CODE_GATEWAY_HINT_HEADERS = "1"
```

#### Codex <a href="#jie-ru-codex" id="jie-ru-codex"></a>

1. 把下方內容存成設定檔。macOS / Linux 存到 `~/.codex/config.toml`；Windows 存到 `%USERPROFILE%\.codex\config.toml`，也就是 `C:\Users\<你的 Windows 帳號>\.codex\config.toml`（可以用記事本開啟或新建）。

```toml
model = "<模型別名>"
model_provider = "ais_modelhub"

[model_providers.ais_modelhub]
name = "AIS ModelHub"
base_url = "<端點>/v1"
wire_api = "responses"
env_key = "AIS_MODEL_GATEWAY_API_KEY"

[agents]
default_subagent_model = "<模型別名>"
```

2. 設定金鑰。macOS / Linux 執行 `export AIS_MODEL_GATEWAY_API_KEY="<你的金鑰>"`；Windows 在 PowerShell 執行 `$env:AIS_MODEL_GATEWAY_API_KEY = "<你的金鑰>"`。
3. 在同一個視窗執行 `codex`（互動），或 `codex exec "…"`（非互動）。

> 注意：設定檔存檔後會一直保留，不用每次重貼；金鑰只對目前的視窗有效，關閉視窗後要重新設定。

#### Qwen Code <a href="#jie-ru-qwen-code" id="jie-ru-qwen-code"></a>

環境有開放 Chat Completions 時才能使用。在終端機貼上執行，再到同一個視窗執行 `qwen`。

macOS / Linux (Bash)：

```bash
export OPENAI_BASE_URL="<端點>/v1"
export OPENAI_API_KEY="<你的金鑰>"
export OPENAI_MODEL="<模型別名>"
```

Windows (PowerShell)：

```powershell
$env:OPENAI_BASE_URL = "<端點>/v1"
$env:OPENAI_API_KEY = "<你的金鑰>"
$env:OPENAI_MODEL = "<模型別名>"
```

#### 直接呼叫 API <a href="#zhi-jie-hu-jiao-api" id="zhi-jie-hu-jiao-api"></a>

想先確認金鑰能不能用，或要在自己的程式裡呼叫模型時，可以直接呼叫 API。範例會請模型用一句話介紹自己，收到回答就代表接入成功。

<details>

<summary>HTTP (curl) · Messages</summary>

macOS / Linux (Bash)：

```bash
export AIS_BASE_URL="<端點>"
export AIS_API_KEY="<你的金鑰>"

curl "$AIS_BASE_URL/v1/messages" \
  -H "Authorization: Bearer $AIS_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -H "Content-Type: application/json" \
  -d '{"model": "<模型別名>", "max_tokens": 1024, "messages": [{"role": "user", "content": "Introduce yourself in one sentence."}]}'
```

Windows (PowerShell)：

```powershell
$env:AIS_BASE_URL = "<端點>"
$env:AIS_API_KEY = "<你的金鑰>"

$body = @{
  model = "<模型別名>"
  max_tokens = 1024
  messages = @(@{ role = "user"; content = "Introduce yourself in one sentence." })
} | ConvertTo-Json -Depth 5
$response = $null
$response = Invoke-RestMethod -Method Post -Uri "$env:AIS_BASE_URL/v1/messages" `
  -Headers @{ Authorization = "Bearer $env:AIS_API_KEY"; "anthropic-version" = "2023-06-01" } `
  -ContentType "application/json; charset=utf-8" -Body $body
($response.content | Where-Object { $_.type -eq "text" }).text
```

</details>

<details>

<summary>HTTP (curl) · Chat Completions</summary>

環境有開放 Chat Completions 時才能使用。

macOS / Linux (Bash)：

```bash
export AIS_BASE_URL="<端點>"
export AIS_API_KEY="<你的金鑰>"

curl "$AIS_BASE_URL/v1/chat/completions" \
  -H "Authorization: Bearer $AIS_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "<模型別名>", "messages": [{"role": "user", "content": "Introduce yourself in one sentence."}]}'
```

Windows (PowerShell)：

```powershell
$env:AIS_BASE_URL = "<端點>"
$env:AIS_API_KEY = "<你的金鑰>"

$body = @{
  model = "<模型別名>"
  messages = @(@{ role = "user"; content = "Introduce yourself in one sentence." })
} | ConvertTo-Json -Depth 5
$response = $null
$response = Invoke-RestMethod -Method Post -Uri "$env:AIS_BASE_URL/v1/chat/completions" `
  -Headers @{ Authorization = "Bearer $env:AIS_API_KEY" } `
  -ContentType "application/json; charset=utf-8" -Body $body
$response.choices.message.content
```

</details>

<details>

<summary>Python · Anthropic SDK</summary>

先執行 `pip install anthropic` 安裝套件。

```python
from anthropic import Anthropic

client = Anthropic(
    base_url="<端點>",
    auth_token="<你的金鑰>",
)

message = client.messages.create(
    model="<模型別名>",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Introduce yourself in one sentence."}],
)
print("".join(block.text for block in message.content if block.type == "text"))
```

</details>

<details>

<summary>Python · OpenAI SDK</summary>

環境有開放 Chat Completions 時才能使用。先執行 `pip install openai` 安裝套件。

```python
from openai import OpenAI

client = OpenAI(
    base_url="<端點>/v1",
    api_key="<你的金鑰>",
)

response = client.chat.completions.create(
    model="<模型別名>",
    messages=[{"role": "user", "content": "Introduce yourself in one sentence."}],
)
print(response.choices[0].message.content)
```

</details>

<details>

<summary>向量嵌入模型：HTTP (curl) 與 OpenAI SDK (Python)</summary>

環境有開放向量嵌入模型時才能使用。向量嵌入模型的「接入方式」只有這兩種，金鑰也沒有護欄設定。

HTTP (curl)，macOS / Linux (Bash)：

```bash
export OPENAI_BASE_URL="<端點>/v1"
export OPENAI_API_KEY="<你的金鑰>"
export OPENAI_EMBEDDING_MODEL="<模型別名>"

curl "$OPENAI_BASE_URL/embeddings" \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d "{\"model\": \"$OPENAI_EMBEDDING_MODEL\", \"input\": [\"Hello, world\"], \"encoding_format\": \"float\"}"
```

HTTP (curl)，Windows (PowerShell)：

```powershell
$env:OPENAI_BASE_URL = "<端點>/v1"
$env:OPENAI_API_KEY = "<你的金鑰>"
$env:OPENAI_EMBEDDING_MODEL = "<模型別名>"

$body = @{ model = $env:OPENAI_EMBEDDING_MODEL; input = @("Hello, world"); encoding_format = "float" } | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri "$env:OPENAI_BASE_URL/embeddings" `
  -Headers @{ Authorization = "Bearer $env:OPENAI_API_KEY" } `
  -ContentType "application/json" -Body $body
```

OpenAI SDK (Python)，先執行 `pip install openai` 安裝套件：

```python
from openai import OpenAI

client = OpenAI(
    base_url="<端點>/v1",
    api_key="<你的金鑰>",
)

response = client.embeddings.create(
    model="<模型別名>",
    input=["Hello, world"],
    encoding_format="float",
)
print(len(response.data[0].embedding))
```

</details>

### 身分上報 <a href="#shen-fen-shang-bao" id="shen-fen-shang-bao"></a>

用量歸屬為「依使用者」的金鑰，適合一支金鑰給多人使用、但用量要算在各自名下的情況。開發工具要在請求標頭 `X-AIS-User` 帶上使用者自己的 AIS 帳號。Claude Code 在環境變數加上：

```
export ANTHROPIC_CUSTOM_HEADERS="X-AIS-User: <你的 AIS 帳號>"
```

Windows 的 PowerShell 寫成 `$env:ANTHROPIC_CUSTOM_HEADERS = "X-AIS-User: <你的 AIS 帳號>"`，也可以在「接入方法」視窗切到「Windows (PowerShell)」分頁複製。

* 帶上的帳號必須存在、已啟用，並有這個模型的使用權限，否則請求會被拒絕。
* 沒有帶上帳號時，依「未上報處理」的設定放行或拒絕；放行時用量算在金鑰建立者，紀錄標為「未知使用者」。
* 同一支金鑰 24 小時內有 2 位以上使用者上報時，清單的「用量歸屬」會顯示「依使用者（24 小時內 N 人）」，方便看出金鑰被多人共用。

> 注意：
>
> * AI Studio 不會驗證上報的帳號是不是本人。知道金鑰的人可以填別人的帳號，用量與預算會算在被填的使用者身上，建議搭配費用上限限制單支金鑰的花費。
> * 上報身分後，管理員可以在[對話監控](../fen-xi-zhi-nan/dui-hua-jian-kong.md)看到該使用者的對話。

### 費用上限 <a href="#fei-yong-shang-xian" id="fei-yong-shang-xian"></a>

在金鑰視窗的「進階設定」打開「設定費用上限」，填寫「費用上限（USD）」與「重置週期」，可以避免單支金鑰花費過多。

* 金額要大於 0，最多 2 位小數。關掉「設定費用上限」即不限制。
* 這是軟上限，以預估費用（含判斷模型費用）計算：進行中的請求不會中斷，實際花費可能略超過上限。
* 重置週期可選「每月」（預設）、「每週」、「每日」或「不重置（累計）」，以台北時間計算：每月從 1 日、每週從週一、每日從 00:00 起算；「不重置」從金鑰建立時起累計。重置金鑰不會讓已用金額歸零。
* 達到上限後，這支金鑰的請求會被擋下，紀錄的狀態顯示「已達費用上限」；清單的「本期已用 / 上限」會標示「已達上限」。

> 注意：模型查不到單價時，呼叫費用會以 $0 計算，上限可能不會生效。儲存時畫面會提示。

### 用量 <a href="#yong-liang" id="yong-liang"></a>

「用量」子分頁顯示整個模型透過模型 API 的用量。從左上角的區間選單選擇「最近 7 天」、「最近 30 天」、「本月」（預設）或「自訂」；「自訂」可以選到分鐘，起日不可晚於迄日。點擊「更新」可重新載入。

* **用量摘要**：請求數、Token（輸入／輸出）、費用（含判斷模型費用，下方分列上游與判斷的費用）、錯誤率（HTTP 4xx、5xx，含用戶端中斷）、護欄次數。
* **每日趨勢**：每天的輸入、輸出 Token 與請求數。
* **排行**：可切換「依金鑰」或「依歸屬對象」，列出請求數、Token、費用、錯誤率與護欄次數。

費用依各模型公開單價估算，可能與實際帳單略有差異。

### 紀錄 <a href="#ji-lu" id="ji-lu"></a>

「紀錄」子分頁列出每一次呼叫，新的在前。可依請求時間、金鑰、歸屬對象、狀態、護欄結果、護欄方向（輸入或輸出）或請求編號篩選。請求被擋下或發生錯誤時，錯誤訊息會附上請求編號，貼進「請求編號」篩選即可找到那一筆。

<figure><img src="../.gitbook/assets/model-api-logs.png" alt="模型 API 呼叫紀錄"><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/call-log-details-tabs.png" alt="呼叫紀錄詳細分頁（識別碼已遮蔽）"><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/call-log-details-conversation.png" alt="從呼叫紀錄開啟 Conversation（識別碼已遮蔽）"><figcaption></figcaption></figure>

「使用者」欄依金鑰類型顯示：上報的使用者名稱、「建立者（姓名）」（依建立者的金鑰），或「未知使用者」（依使用者的金鑰但沒有上報）。

點擊列上的「詳細」，會開啟「呼叫紀錄詳細」視窗：

| 分頁       | 說明                                                                                                              |
| -------- | --------------------------------------------------------------------------------------------------------------- |
| Metadata | 請求編號、時間、狀態、金鑰、呼叫身分、使用的開發工具、請求與實際轉送的模型、延遲、Token 與費用等資訊。AI Studio 或 Portal 管理員可以點擊「在 Conversation 開啟」，查看這次呼叫的對話內容 |
| 護欄事件     | 這次呼叫的護欄結果、護欄方向、命中次數與判斷耗時。命中的規則名稱會寫在回給開發工具的錯誤訊息裡                                                                 |
| 內容       | 保存的原始請求與回應，切到「請求」或「回應」才會讀取，也可以「下載完整內容」。每次查看或下載都會寫入稽核紀錄                                                          |

> 注意：原始請求與回應是短期除錯用的資料，依系統設定預設只保存失敗的呼叫、圖片不保存，超過保存天數會自動清除，詳見[配置 - 模型閘道](pei-zhi.md#mo-xing-zha-dao)。沒有保存或已清除時，「內容」分頁會說明原因。

### 護欄 <a href="#hu-lan" id="hu-lan"></a>

模型 API 的護欄在各支金鑰設定（「輸入護欄」「輸出護欄」），規則沿用「配置」的系統護欄，詳見[配置 - 系統護欄](pei-zhi.md#xi-tong-hu-lan)。每支金鑰的護欄狀態顯示在金鑰清單的「護欄」欄。

* **輸入檢查什麼**：只檢查最新一輪使用者自己輸入的文字。先比對關鍵字、個人識別資訊（PII）、URL、自訂正規表示式與遮蔽規則，再由 LLM 判斷。
* **輸出檢查**：金鑰打開輸出護欄時，模型的回應會依系統層輸出規則檢查，通過才送出。
* **擋下時**：輸入被擋下時請求不會送到模型，開發工具會收到 HTTP 400，錯誤訊息附上規則名稱與請求編號。
* **沒有規則時**：系統層該方向沒有生效的規則時，金鑰的護欄開著也不會檢查，「護欄」欄會顯示「未生效」。

> 注意：護欄用來擋住一般使用者不小心送出的內容。刻意改造請求的開發工具仍可能繞過檢查，不能當成強制性的政策攔截。

### 常見問題 <a href="#chang-jian-wen-ti" id="chang-jian-wen-ti"></a>

<details>

<summary>要在哪裡設定模型的使用權限？</summary>

使用金鑰的人要有這個模型的使用權限，否則開發工具會收到 403。「依建立者」的金鑰要加金鑰建立者；「依使用者」的金鑰要加每一位上報的使用者。

1. 到 **系統設定 → ModelHub**，點擊模型名稱進入詳細設定。
2. 切到「權限」分頁。
3. 加入使用者，並給讀取以上的權限。

授權後最多約 1 分鐘生效，稍等一下再試即可。權限操作的詳細說明請參照[權限操作功能介紹- 物件角色權限](../ru-men-zhi-nan/quan-xian-cao-zuo-gong-neng-jie-shao.md#jue-se-quan-xian)。

如果 403 的錯誤訊息提到費用上限或配額，代表這支金鑰已達費用上限，或使用者的配額已用完，詳見上方「費用上限」。

</details>

<details>

<summary>開發工具連線時出現憑證無法驗證的錯誤</summary>

例如出現 `UNABLE_TO_VERIFY_LEAF_SIGNATURE` 或 `SEC_E_UNTRUSTED_ROOT`，通常是這台電腦還沒有信任端點所用的根憑證，與金鑰無關。請向 AI Studio 管理員取得根憑證檔，再依開發工具設定：

* **Claude Code**：設定環境變數 `NODE_EXTRA_CA_CERTS`，值填根憑證檔的路徑。Claude Code 預設不讀 Windows 的憑證存放區，已匯入 Windows 仍要設定。
* **Qwen Code**：同樣設定 `NODE_EXTRA_CA_CERTS`。
* **Codex**：設定環境變數 `CODEX_CA_CERTIFICATE`，值填根憑證檔的路徑。
* **curl**：加上 `--cacert <根憑證檔的路徑>`；Windows 的 curl 另加 `--ssl-no-revoke`。

以根憑證檔放在 `C:\certs\root-ca.crt` 為例，`NODE_EXTRA_CA_CERTS` 可以這樣設定：

* **Windows，只對目前的 PowerShell 視窗有效**：`$env:NODE_EXTRA_CA_CERTS = "C:\certs\root-ca.crt"`，在同一個視窗啟動開發工具。
* **Windows，長期有效**：在 PowerShell 執行 `setx NODE_EXTRA_CA_CERTS "C:\certs\root-ca.crt"`，再關掉並重新開啟終端機。
* **macOS、Linux**：在 shell 設定檔（例如 `~/.zshrc`）加入 `export NODE_EXTRA_CA_CERTS="$HOME/certs/root-ca.crt"`。

環境變數只在工具啟動時讀取，設定後要重新啟動工具（或重新開啟終端機）。照上面設定後仍出現憑證錯誤，代表端點本身的憑證有問題（例如已過期），使用者端無法解決，請 AI Studio 管理員確認端點的憑證。

請不要用 `curl -k`、`NODE_TLS_REJECT_UNAUTHORIZED=0` 等關閉憑證驗證的方式代替，金鑰會在未驗證的連線上送出。

</details>

<details>

<summary>呼叫回傳 401 或「Invalid API key」</summary>

金鑰無效，常見原因：

* 貼上時多了或少了字元，或沒有把 `<你的金鑰>` 連同角括號一起換掉。
* 金鑰已停用、撤銷或重置過（重置後舊金鑰立即失效）。
* 金鑰已到期，錯誤訊息為「API key has expired」。

請到金鑰清單確認這支金鑰的狀態。重置過就改用新的金鑰；忘記保存新金鑰時，只能再重置一次。

「依使用者」的金鑰若錯誤代碼是 `invalid_caller`，表示 `X-AIS-User` 帶的帳號不存在，請確認填的是自己的 AIS 帳號。

</details>

<details>

<summary>Claude Code 長時間回應到一半中斷</summary>

可以調高 Claude Code 的環境變數 `CLAUDE_STREAM_IDLE_TIMEOUT_MS`；Codex 對應的設定是 `stream_idle_timeout_ms`。金鑰打開輸出護欄時，回應要整段生成完才送出，等待時間會變長。

</details>

## 各功能的模型建議 <a href="#ge-gong-neng-de-mo-xing-jian-yi" id="ge-gong-neng-de-mo-xing-jian-yi"></a>

AI Studio 有多個地方需要設定模型，例如 Agent 使用的對話模型、知識庫的嵌入模型、重新排序模型與語音轉錄。不同模型支援的能力不同，採購模型 API 或規劃地端部署前，可先參考本頁確認模型是否符合使用情境，避免購買後才發現無法用在某些功能。

> 表格內依建議順序排列。實際可選用的模型依系統管理員的設定而定。

### 對話模型 <a href="#dui-hua-mo-xing" id="dui-hua-mo-xing"></a>

| 模型               | 部署 | 建議定位      | 工具使用 | 看圖／PDF | 語音轉錄 | 備註                      |
| ---------------- | -- | --------- | ---- | ------ | ---- | ----------------------- |
| gpt-6.1-sol      | 雲端 | 主力        | ✓    | ✓      | ✗    | 推理能力較強，可處理約 92 萬 tokens |
| claude-sonnet-5  | 雲端 | 主力        | ✓    | ✓      | ✗    | 可處理約 100 萬 tokens       |
| gemini-2.5-pro   | 雲端 | 主力        | ✓    | ✓      | ✓    | 可兼任語音轉錄                 |
| gpt-6-luna       | 雲端 | 成本考量      | ✓    | ✓      | ✗    | 目前成本最低；重新排序首選           |
| gpt-5.6-luna     | 雲端 | 成本考量      | ✓    | ✓      | ✗    | 成本約為 gpt-6-luna 的兩倍     |
| gpt-5.4-mini     | 雲端 | 重新排序      | ✓    | ✓      | ✗    | 回應快                     |
| gemini-2.5-flash | 雲端 | 語音轉錄、重新排序 | ✓    | ✓      | ✓    | 語音轉錄首選；回應快、成本低          |
| Qwen3.8-27B      | 地端 | 主力        | ✓    | ✓      | ✗    | 內部已部署驗證，思考長度可調          |
| GLM-5 系列         | 地端 | 主力        | ✓    | 依版本    | ✗    | GLM-5.3 起無法關閉思考         |
| DeepSeek-V4      | 地端 | 主力        | ✓    | 依版本    | ✗    | 思考長度可調                  |

### 嵌入與重新排序專用模型 <a href="#qian-ru-yu-chong-xin-pai-xu-zhuan-yong-mo-xing" id="qian-ru-yu-chong-xin-pai-xu-zhuan-yong-mo-xing"></a>

| 模型                     | 部署 | 文字嵌入 | 多模態嵌入 | 重新排序 | 備註             |
| ---------------------- | -- | ---- | ----- | ---- | -------------- |
| text-embedding-3-large | 雲端 | ✓    | ✗     | ✗    | 檢索品質較高，內部最常使用  |
| text-embedding-3-small | 雲端 | ✓    | ✗     | ✗    | 成本較低           |
| gemini-embedding-2     | 雲端 | ✓    | ✓     | ✗    | 文字與多模態皆可，內部已使用 |
| Qwen3-Embedding-8B     | 地端 | ✓    | ✗     | ✗    | 內部已部署驗證        |
| bge-m3                 | 地端 | ✓    | ✗     | ✗    | 硬體需求較低         |
| Qwen3-Reranker-8B      | 地端 | ✗    | ✗     | ✓    | 內部已部署驗證        |

#### 注意事項 <a href="#zhu-yi-shi-xiang" id="zhu-yi-shi-xiang"></a>

1. **所有對話模型都可以兼任一般對話與重新排序**；重新排序也可以改用專用的重新排序模型。
2. **Agent 綁定知識庫時，模型必須支援工具使用。**
3. **語音轉錄要用支援音訊輸入的對話模型（例如 Gemini），或 OpenAI、MixRoute 的轉錄模型（例如 Whisper、gpt-4o-transcribe）**；目前沒有建議的地端模型，地端部署建議搭配雲端模型。GPT 系列的對話模型（含 gpt-6、Luna）不支援音訊輸入。
4. **更換知識庫的嵌入模型需要重建向量資料**，重建期間使用此知識庫的 Agent 將無法從中檢索內容。建立知識庫前請先確認要使用的嵌入模型。
5. **多模態知識庫需同時具備**：多模態嵌入模型（雲端建議 gemini-embedding-2；地端目前沒有建議版本），以及支援看圖的對話模型。詳見 [以圖搜圖](../zhi-shi-ku-zhi-nan/yi-tu-sou-tu.md)。

### 名詞說明 <a href="#ming-ci-shuo-ming" id="ming-ci-shuo-ming"></a>

採購時可對照模型原廠文件的寫法，確認模型是否具備所需能力。

| 本文用語   | 意思                       | 原廠文件常見寫法                  |
| ------ | ------------------------ | ------------------------- |
| 工具使用   | 模型可依需要呼叫知識庫搜尋等工具         | Function Calling、Tool Use |
| 看圖     | 可讀取圖片內容                  | Vision、Image Input        |
| PDF 輸入 | 可直接讀取 PDF 檔              | PDF Input、File Input      |
| 音訊輸入   | 可直接讀取音訊，用對話模型做語音轉錄時需要此能力 | Audio Input               |
| 嵌入     | 把文字或圖片轉成向量，供知識庫搜尋        | Embeddings                |
| 多模態    | 可同時處理文字與圖片等多種資料          | Multimodal                |
| 重新排序   | 依與問題的相關程度重新排序知識庫搜尋結果     | Rerank                    |

## 查看使用中的 Agent <a href="#cha-kan-shi-yong-zhong-de-agent" id="cha-kan-shi-yong-zhong-de-agent"></a>

將滑鼠移到模型清單的任一列，點擊「使用中的 Agent」按鈕，可查看目前有哪些 Agent 使用這個模型，包含 Agent 的推論模型、重新排序模型，以及工作流程節點使用的模型。視窗會列出每個 Agent 的發布狀態、名稱、建立者與使用的模型。

![模型清單的使用中 Agent 按鈕](../.gitbook/assets/28-model-agent-in-use-button.png)

![模型使用中的 Agent 視窗](../.gitbook/assets/28-model-agent-in-use-dialog.png)

> 注意：「使用中的 Agent」按鈕只有模型管理員看得到。

### 停用或修改前的提醒 <a href="#ting-yong-huo-xiu-gai-qian-de-ti-xing" id="ting-yong-huo-xiu-gai-qian-de-ti-xing"></a>

模型正被 Agent 或 Routing 使用時，進行下列動作前，系統會先列出受影響的項目，確認後才會繼續：

| 動作                                                | 系統行為                                                |
| ------------------------------------------------- | --------------------------------------------------- |
| 停用（清單、快速編輯或內頁）                                    | 列出受影響的 Agent 與工作流程模板。停用單一模型時，可以順便替換成其他模型，詳見下方「停用模型」 |
| 停用 Routing 正在使用的模型                                | 列出受影響的 Routing，並說明會改用相鄰等級的模型。停用後會通知 Routing 的建立者    |
| 在內頁修改會影響回應的設定後儲存（例如模型供應商、模型、API 基礎網址、API 金鑰或推論參數） | 列出受影響的 Agent，確認後才儲存                                 |
| 啟用                                                | 不會檢查，直接啟用                                           |

沒有 Agent 或 Routing 使用時，停用會直接完成，不會再跳出確認。若系統暫時查不到是否有 Agent 使用（例如連線逾時），停用前會詢問「無法確認「模型名稱」的使用狀況，仍要停用嗎？」，確認後才停用。刪除模型的流程詳見下方「刪除模型」。

## 停用模型

停用的模型仍會留在清單中，之後可以重新啟用。模型正被 Agent 或工作流程模板使用時，會出現「停用「模型名稱」時要替換模型嗎？」視窗，可以順便把這些項目改用其他模型，不需要逐一修改。

{% hint style="warning" %}
**待補圖**：ModelHub → 停用一個有 Agent 使用的模型後出現的視窗，標註 1「只停用，不替換」、2「替換為其他模型」、3「替換為」下拉選單、4 受影響的 Agent 與工作流程模板清單、5「替換並停用」
{% endhint %}

1. 在清單、快速編輯或模型的詳細設定頁停用模型。
2. 在視窗中確認有哪些 Agent 與工作流程模板受影響。
3. 選擇 **只停用，不替換** 或 **替換為其他模型**，兩者的差別見下表。
4. 選擇替換時，在「替換為」選擇要改用的模型。清單只會列出已啟用、同類型的模型。
5. 點擊 **替換並停用**；選擇不替換時，按鈕會顯示 **停用**。

| 選項      | 停用期間                            | 重新啟用模型後     |
| ------- | ------------------------------- | ----------- |
| 只停用，不替換 | 使用它的 Agent 可能改用系統預設模型，或無法執行部分功能 | 恢復使用原本的模型   |
| 替換為其他模型 | 使用它的 Agent 與工作流程模板改用新模型         | 不會自動換回原本的模型 |

* 沒有其他已啟用的同類型模型時，只能選擇「只停用，不替換」。
* 一次停用多個模型時不會替換；要替換請逐一停用。
* 向量嵌入模型正被知識庫使用時無法停用，因為停用後會搜尋不到知識庫的內容。請先到這些知識庫改用其他模型並重建索引。一次停用多個模型時，會略過這類模型，其餘照常停用。
* 停用後，受影響 Agent 的建立者、管理者與編輯者會收到系統通知與 Email，內容列出和自己有關的 Agent。不論有沒有替換都會通知。

## 刪除模型 <a href="#shan-chu-mo-xing" id="shan-chu-mo-xing"></a>

在模型資料列右側按下「刪除」。系統會先確認這個模型的使用狀況（視窗顯示「正在確認這個模型的使用狀況…」），再依結果顯示不同的視窗：

| 使用狀況                             | 視窗                     | 處理方式                                            |
| -------------------------------- | ---------------------- | ----------------------------------------------- |
| 沒有 Agent 或工作流程模板使用這個模型           | 一般的刪除確認                | 按「刪除」即可                                         |
| 有 Agent 或工作流程模板在用，且有其他已啟用的同類型模型  | 「替換並刪除模型」              | 必須選擇一個替換模型，系統會把這些 Agent 與工作流程模板改用新模型後再刪除，詳見下方步驟 |
| 有 Agent 或工作流程模板在用，但沒有其他已啟用的同類型模型 | 「無法刪除「模型名稱」」           | 請先建立或啟用另一個同類型的模型再刪除；可直接按視窗中的「建立模型」              |
| 向量嵌入模型正被知識庫使用                    | 「無法刪除「模型名稱」」           | 無法刪除也無法替換，因為換模型會讓既有的向量對不上。請先到這些知識庫改用其他模型並重建索引   |
| 模型正被 Routing 使用                  | 提示目前有幾個 Routing 引用這個模型 | 無法刪除。請先到這些 Routing 改用其他模型，再回來刪除                 |

模型沒有批次刪除，請在每一列分別按「刪除」。

### 替換並刪除模型 <a href="#ti-huan-bing-shan-chu-mo-xing" id="ti-huan-bing-shan-chu-mo-xing"></a>

![替換並刪除模型：受影響項目](../.gitbook/assets/29-model-replace-delete-1.png)

![替換並刪除模型：替換設定與繼續](../.gitbook/assets/29-model-replace-delete-2.png)

1. 在模型資料列右側按下「刪除」。
2. 「替換並刪除模型」視窗會列出受影響的 Agent 與工作流程模板。
3. 在「替換為」選擇要改用的模型。清單只會列出已啟用、同類型的模型。
4. 按「繼續」，再次確認要將所有使用舊模型的項目改為新模型後，按「刪除」。

* 使用此模型的工作流程模板也會一併改用新模型，之後由模板建立的 Agent 就不會指向已刪除的模型。
* 刪除完成後，受影響 Agent 的建立者會收到一則站內通知「模型「舊模型」已刪除，您的 Agent 改用「新模型」」，內容列出他建立、已改用新模型的 Agent，提醒他確認這些 Agent 的表現是否符合預期。
* 替換並刪除後無法復原。

{% hint style="warning" %}
刪除前，請先確認該模型是否仍被配置設定、Agent、知識庫或其他功能使用，以免相關功能無法正常執行。
{% endhint %}

## 權限 <a href="#quan-xian" id="quan-xian"></a>

{% hint style="info" %}
ModelHub 只開放給 AI Studio 管理員使用，因此沒有模組清單權限設定。
{% endhint %}

### 模型權限 <a href="#mo-xing-quan-xian" id="mo-xing-quan-xian"></a>

角色權限說明請參照 [模組權限角色介紹- 模型權限](../ru-men-zhi-nan/quan-xian-gong-neng-jie-shao.md#mo-xing)。

權限設定說明請參照 [權限操作功能介紹- 物件角色權限](../ru-men-zhi-nan/quan-xian-cao-zuo-gong-neng-jie-shao.md#jue-se-quan-xian)。

# 整合

## **Web App**

Agent 可以嵌入到網頁中以提供問答服務，如下所示：

<figure><img src="../.gitbook/assets/image (191).png" alt=""><figcaption></figcaption></figure>

若要將 Agent 嵌入網站，請使用此功能產生前端嵌入程式碼。

### 建立 Web App

<figure><img src="../.gitbook/assets/v210-webapp-create-1.jpg" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/v210-webapp-create-2.jpg" alt=""><figcaption></figcaption></figure>

1. 在 Agent 功能選單中點擊「整合」。
2. 選擇「Web App」分頁。
3. 點擊右上角的「建立」。
4. 完成下列設定：

| 設定                | 說明                                                                                                 |
| ----------------- | -------------------------------------------------------------------------------------------------- |
| **名稱**            | 輸入 Web App 名稱，方便在清單中辨識用途。可點擊欄位右側的按鈕設定多語言名稱，請參閱 [多國語言設定](guan-li-agent.md#duo-guo-yu-yan-she-ding)。 |
| **描述**            | 輸入 Web App 的用途說明。可點擊欄位右側的按鈕設定多語言描述，請參閱 [多國語言設定](guan-li-agent.md#duo-guo-yu-yan-she-ding)。         |
| **允許分享**          | 開啟後，Agent 可依使用者要求為對話及其中的檔案建立分享連結；連結建立時只有擁有者能開啟。                                                    |
| **保留對話**          | 預設開啟。開啟時，使用者重新整理網頁或下次開啟時，會接續上一段對話。                                                                 |
| **Token 用量歸屬**    | 固定為「依建立者」，無法變更。透過此 Web App 產生的 Token 用量都計入建立者。                                                     |
| **權限歸屬**          | 固定為「依建立者」，無法變更。Web App 執行時套用建立者的使用者權限。                                                             |
| **語言**            | 對話視窗的介面語言。                                                                                         |
| **每分鐘請求限制 (RPM)** | 每分鐘允許的請求數。                                                                                         |
| **到期日**           | 視需要設定 Web App 的使用期限。                                                                               |
| **外觀**            | 設定網頁上啟動鈕的圖示、位置與對話視窗的展開方式，詳見[調整 Web App 外觀](zheng-he.md#tiao-zheng-web-app-wai-guan)。不設定時使用預設外觀。    |

5. 點擊「儲存」完成建立。

> Web App 目前不支援「依使用者」，Token 用量與權限都會歸屬於建立該 Web App 的開發者，詳細說明請參閱 [Token 計量歸屬](zheng-he.md#token-ji-liang-gui-shu)。

### 調整 Web App 外觀 <a href="#tiao-zheng-web-app-wai-guan" id="tiao-zheng-web-app-wai-guan"></a>

網站的角落已經有其他按鈕，或想換成公司自己的圖示時，可以在建立或編輯視窗展開「外觀」調整。

<figure><img src="../.gitbook/assets/webapp-appearance.jpg" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>啟動鈕圖示</td><td>選擇「內建：Pico（預設）」或「上傳的圖片」。內建圖示會依對話狀態換表情，上傳的圖片不會。圖片限 PNG、JPG、WebP，200 KB 以內，建議使用 88×88 px 以上的正方形，會裁成圓形顯示</td></tr><tr><td>2</td><td>位置</td><td>啟動鈕在網頁上的位置，可選右下（預設）、右中、右上、左下、左中或左上</td></tr><tr><td>3</td><td>水平微調／垂直微調</td><td>啟動鈕預設距離邊緣 20 px，這裡的數值會加上去。可填 -100 到 300 的整數，預設為 0</td></tr><tr><td>4</td><td>展開方式</td><td>「並排（預設）」會把網頁內容往左推，兩邊都看得到；「覆蓋」會蓋在網頁上。對話視窗一律從右側展開，畫面太窄時自動改用覆蓋</td></tr><tr><td>5</td><td>還原預設</td><td>把外觀設定全部改回預設值</td></tr></tbody></table>

> 注意：網站上的嵌入程式碼如果也寫了位置或展開方式，會以嵌入程式碼為準。改了外觀但網頁沒有變化時，請網站開發人員確認嵌入程式碼中的 `position`、`offset-x`、`offset-y` 與 `panel-mode`。

使用者也可以自己拖拉對話視窗的左緣調整寬度，下次開啟時會維持上次的寬度。

### 設定對話視窗的開啟方式與按鈕

想讓使用者一進入網頁就看到對話，或拿掉用不到的按鈕時，可以請網站開發人員在嵌入程式碼的 `<profetai-copilot>` 標籤加上下列屬性。這些設定只能寫在嵌入程式碼，沒有設定畫面；不加時維持原本的行為。

| 屬性                   | 效果                                               |
| -------------------- | ------------------------------------------------ |
| `auto-open`          | 網頁載入後自動打開對話視窗，不用先點擊啟動鈕。使用者關閉後不會再自動打開，重新載入網頁才會再打開 |
| `default-fullscreen` | 對話視窗每次打開都是全螢幕，使用者仍可以收合成一般大小                      |
| `hide-buttons`       | 隱藏指定的按鈕，多個名稱以逗號分隔                                |

例如，網頁載入後直接以全螢幕顯示對話，並隱藏亮暗色切換與關閉按鈕：

```html
<profetai-copilot auto-open default-fullscreen hide-buttons="theme,close"></profetai-copilot>
```

常用的按鈕名稱如下，完整清單請查看 Web App 詳細資訊中的「Profetai Copilot — 使用說明」分頁：

| 名稱                | 隱藏的按鈕                                          |
| ----------------- | ---------------------------------------------- |
| `theme`           | 切換亮色／暗色                                        |
| `fullscreen`      | 展開成全螢幕／收合。和 `default-fullscreen` 一起使用時，會固定在全螢幕 |
| `new-chat`        | 開啟新對話                                          |
| `close`           | 關閉對話視窗                                         |
| `upload`          | 上傳檔案。貼上檔案也會一併停用                                |
| `prompt-template` | 提示詞模板。輸入「/」也不會出現清單                             |
| `feedback`        | 回答的「這個回答很好」與「這個回答有問題」                          |
| `usage`           | 回答的 Token 用量                                   |
| `launcher`        | 啟動鈕與問候語                                        |

> 注意：
>
> * 隱藏按鈕只影響畫面，不是權限控管。
> * 隱藏 `close` 時，如果對話視窗是全螢幕，請在網頁上另外提供關閉的方式，否則使用者回不到網頁。
> * 隱藏 `launcher` 時，請搭配 `auto-open`，或由網頁自己打開對話視窗。

### 管理 Web App

<figure><img src="../.gitbook/assets/v210-webapp-list.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/v210-webapp-embed.jpg" alt=""><figcaption></figcaption></figure>

建立完成的 Web App 會顯示於清單中，可查看其啟用狀態、名稱、建立者、最後修改時間、到期日與描述。

點擊清單工具列的篩選，可以依啟用狀態、名稱、建立者、修改日期或到期日篩選。點擊「我的清單」，可以只列出自己建立的項目；Agent API、Webhook、A2A 與 Bot 的清單也有同樣的功能。

* 綠色狀態表示 Web App 已啟用。
* 將滑鼠移到 Web App 列上，可使用「呼叫紀錄」、「編輯」與「刪除」功能。沒有編輯權限時，只會看到「呼叫紀錄」。
* 點擊「編輯」可修改建立時的設定，或關閉「啟用」。
* 點擊 Web App 名稱，會從右側開啟詳細資訊，分成兩個分頁：
  * **嵌入：** 查看並複製嵌入程式碼。
  * **Profetai Copilot — 使用說明：** 給網站開發人員看的嵌入說明，包含不同網站的嵌入方式與可設定的屬性。

> 每個 Agent 可以建立多個 Web App，各自擁有獨立的 API 金鑰與嵌入程式碼，方便分別管理不同網站的到期日與使用限制。

### 讓 Agent 知道網頁上的資訊 <a href="#rang-agent-zhi-dao-wang-ye-zi-xun" id="rang-agent-zhi-dao-wang-ye-zi-xun"></a>

網站開發人員可以在嵌入的網頁加上幾行程式，讓 Agent 知道使用者正在看什麼。例如使用者在訂單頁面問「這張單為什麼還沒出貨？」，Agent 就知道是哪一張訂單，不需要使用者再輸入一次。

| 方法                     | 用途                                                                                                                                                 |
| ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `setContext`           | 告訴 Agent 使用者目前在哪一頁、正在看什麼資料，上限 8 KB。請不要放入登入憑證                                                                                                       |
| `setHeader`            | 帶入要交給 MCP 工具的值，例如員工編號。管理員要先在 MCP 的標頭或工具參數設定對應的變數，詳見 [MCP - 在參數與標頭中使用變數](../neng-li-zhi-nan/mcp.md#zai-can-shu-yu-biao-tou-zhong-shi-yong-bian-shu) |
| `askNew`、`sendMessage` | 從網頁上的按鈕幫使用者提問，可以附上檔案。加上 `autoSend: false` 時只會把文字放進輸入框，由使用者確認後再送出                                                                                   |

完整寫法與範例請查看 Web App 詳細資訊中的「Profetai Copilot — 使用說明」分頁。

每則訊息都要帶的值，可以直接寫在嵌入程式碼的 `window.profetAIChatBotConfig.header` 當作預設值，網頁不一定要呼叫 `setHeader`。兩邊有同名的值時，以 `setHeader` 為準。

> 注意：
>
> * 舊的 `setTokenProvider` 已不建議使用，請改用 `setHeader`。
> * AI Studio 前面有反向代理時，請放行 `X-Copilot-Host-Headers` 標頭，否則 `setHeader` 帶入的值會遺失。

## Agent API

Agent API 是用於驗證身分的存取金鑰，讓系統在呼叫 Agent API 時，能辨識請求來源並套用對應的權限與使用配額。請妥善保管您的 Agent API，避免外流；若您懷疑金鑰已被洩漏，建議立即更換並更新所有已使用該金鑰的整合設定。

想查看呼叫方式與範例時，點擊搜尋框旁的「文件」，會在新分頁開啟使用者手冊的「[Agent API 整合](agent-api-zheng-he.md)」頁面。系統沒有提供手冊時，不會顯示這個按鈕。

### 建立 Agent API

<figure><img src="../.gitbook/assets/agent-api-create-2.jpg" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/create-agent-api.png" alt=""><figcaption></figcaption></figure>

1. 在 Agent 功能選單中點擊「整合」。
2. 選擇「Agent API」分頁。
3. 點擊右上角的「建立」。
4. 完成下列設定：

| 設定             | 說明                                                                                                                                                      |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Agent ID**   | 系統自動帶入目前 Agent 的 ID，無法修改。                                                                                                                               |
| **名稱**         | 輸入 Agent API 名稱，方便在清單中辨識用途。                                                                                                                             |
| **Token 用量歸屬** | 指定透過此 Agent API 呼叫所產生的 Token 用量歸屬。                                                                                                                      |
| **權限歸屬**       | 指定透過此 Agent API 呼叫 Agent 時套用的使用者權限。                                                                                                                     |
| **速率限制**       | 開啟後，可在「每分鐘請求上限 (RPM)」設定每分鐘允許的請求數。                                                                                                                       |
| **到期日**        | 如有需要，可設定 Agent API 的到期日。到期日當天整天都可以使用，當天 23:59:59 之後才失效；也可以選今天。已過期的 Agent API 仍可開啟編輯：只修改其他欄位時可以照常儲存，但仍維持過期；要繼續使用請把到期日改成今天以後的日期，改成過去的日期會顯示「過期日必須為未來的時間。」。 |
| **豐富內容**       | 預設關閉，可依需要開啟。開啟後，經此 Agent API 取得的回覆可能包含 HTML 標籤，呼叫端需要能渲染 HTML。詳見 [聊天 Agent - 豐富內容](liao-tian-agent.md#feng-fu-nei-rong)。                                 |
| **允許分享**       | 開啟後，Agent 可依使用者要求為對話及其中的檔案建立分享連結；連結建立時只有擁有者能開啟。                                                                                                         |

Token 用量歸屬與權限歸屬均提供以下選項：

* **依建立者：** 使用 Agent API 建立者作為歸屬對象。
* **依使用者：** 呼叫時在請求中帶入使用者 ID，以該使用者作為歸屬對象，詳見[代指定使用者呼叫](zheng-he.md#dai-zhi-ding-shi-yong-zhe-hu-jiao)。

Token 用量歸屬與權限歸屬可以分別設定。例如權限歸屬維持「依建立者」、Token 用量歸屬選「依使用者」，就能用建立者的權限執行，把 Token 用量計入實際使用的人。被指定的使用者需要有這個 Agent 的使用權限。

5. 點擊「儲存」完成建立。

### 儲存 Agent ID 與 API 金鑰

<figure><img src="../.gitbook/assets/image (655).png" alt=""><figcaption></figcaption></figure>

Agent API 建立完成後，系統會立即顯示：

* **Agent ID**
* **API 金鑰（API Key）**

請在此畫面中複製相關資訊，或點擊「提供下載 JSON」下載並妥善保存。

> 完整的 API 金鑰只會在建立完成時顯示一次。關閉畫面後，將無法再次查看完整金鑰。確認已完成複製或下載後，再點擊「確認」。

API 金鑰可用來呼叫對應的 Agent，應視為敏感資訊妥善保管，不要放在公開的程式碼、文件或前端頁面中。

### 管理 Agent API

<figure><img src="../.gitbook/assets/v210-agent-api-expired.png" alt=""><figcaption></figcaption></figure>

建立完成的 Agent API 會顯示於清單中，可查看其啟用狀態、名稱、建立者、到期日、API 金鑰（僅顯示部分字元）與修改日期。

* 綠色狀態表示 Agent API 已啟用。
* 過了到期日的 Agent API 狀態會變成灰色，滑鼠移到狀態上會顯示「已過期」，這時呼叫會被拒絕。即使原本是停用的，過期後也會顯示「已過期」。
* 點擊清單工具列的篩選，可以依啟用狀態、名稱、建立者、到期日或修改日期篩選。已過期的 Agent API 歸在「停用」。
* 勾選多個 Agent API 後可以批次刪除。沒有刪除權限的項目會略過，確認視窗會列出可以刪除與略過的數量。
* 將滑鼠移到 Agent API 列上，可使用「呼叫紀錄」、「編輯」與「刪除」功能。「呼叫紀錄」可查看這支 Agent API 每次被呼叫的狀態、請求時間與使用者，並可依狀態、請求時間、名稱、Token 用量歸屬或權限歸屬篩選。

### 複製 Endpoint

Endpoint 是 Agent API 的服務入口位置（URL）。系統會將 API 請求送往此位置以執行對應的功能。請依使用情境選擇正確的 Endpoint（例如測試環境或正式環境），避免將請求送往錯誤環境或導致連線失敗。

<figure><img src="../.gitbook/assets/v210-agent-api-endpoint.jpg" alt=""><figcaption></figcaption></figure>

Endpoint 的複製按鈕位於搜尋框旁邊，點擊複製按鈕即可複製 URL。請留意複製 URL 時所在的環境。

### 代指定使用者呼叫 <a href="#dai-zhi-ding-shi-yong-zhe-hu-jiao" id="dai-zhi-ding-shi-yong-zhe-hu-jiao"></a>

Token 用量歸屬或權限歸屬選擇「依使用者」時，呼叫 Agent API 需要在請求的 `metadata` 帶入使用者。可以填**該使用者在 AI Studio 畫面右上角顯示的使用者帳號**，也可以填使用者 ID（UUID）：

| 欄位                            | 何時必填              | 說明                                                                    |
| ----------------------------- | ----------------- | --------------------------------------------------------------------- |
| `metadata.permission_user_id` | 權限歸屬為「依使用者」       | 本次呼叫套用這位使用者的權限。這位使用者必須有這個 Agent 的使用權限                                 |
| `metadata.usage_user_id`      | Token 用量歸屬為「依使用者」 | 本次呼叫的 Token 用量與額度計入這位使用者。可填權限歸屬的使用者、Agent API 建立者，或其他有這個 Agent 使用權限的人 |

請求內容範例（只列出 `metadata`，請與其他請求內容一起送出）：

```json
{
  "metadata": {
    "permission_user_id": "<使用者帳號>",
    "usage_user_id": "<使用者帳號>"
  }
}
```

呼叫失敗時會回傳下列錯誤：

| HTTP 狀態碼 | 錯誤代碼                                                   | 原因                                                          |
| -------- | ------------------------------------------------------ | ----------------------------------------------------------- |
| 400      | `permission_user_id_required`／`usage_user_id_required` | 對應的歸屬選擇「依使用者」，但請求沒有帶入使用者 ID                                 |
| 403      | `assistant_permission_denied`                          | 權限歸屬的使用者沒有這個 Agent 的使用權限                                    |
| 403      | `usage_user_not_allowed`                               | Token 用量歸屬的使用者不是權限歸屬的使用者、不是 Agent API 建立者，也沒有這個 Agent 的使用權限 |
| 503      | `user_lookup_failed`                                   | 系統暫時查不到填入的帳號，請稍後再試                                          |

> 注意：
>
> * 額度檢查看的是 Token 用量歸屬的使用者，這位使用者的額度用完時，呼叫會被擋下。
> * 系統保留的身分（例如 `SYSTEM`）不能填在這兩個欄位。
> * 升級前建立的 Agent API 仍相容舊的 `metadata.user_id` 欄位；新建立的 Agent API 請改用上述兩個欄位。

### 注意事項

* API 金鑰只會完整顯示一次，建立後請立即複製或下載。
* 不要在公開環境中揭露 API 金鑰。
* 分享 Request、錯誤紀錄或畫面截圖前，請先遮蔽 API 金鑰。
* 「速率限制」關閉時，仍可能受到系統層級的請求限制。

## Webhook

Webhook 可讓外部系統主動將事件或資料傳送給 Agent，例如訂單狀態、系統通知或其他服務事件，再由 Agent 進行處理與回應。

Webhook 會自動與建立時所在的 Agent 綁定，因此外部系統不需要另外指定 Agent，只需將事件送往系統產生的 Webhook 端點即可。

### 建立 Webhook

<figure><img src="../.gitbook/assets/v210-webhook-list.jpg" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/v210-webhook-create.jpg" alt=""><figcaption></figcaption></figure>

1. 選擇「整合 > Webhook」。
2. 點擊右上角的「建立」。
3. 完成下列設定：

| 設定             | 說明                                                  |
| -------------- | --------------------------------------------------- |
| **名稱**         | 輸入 Webhook 名稱，方便在清單中辨識用途。                           |
| **Token 用量歸屬** | 指定本次 Webhook 執行所產生的 Token 用量歸屬。                     |
| **權限歸屬**       | 指定 Webhook 執行時套用的使用者權限。                             |
| **速率限制**       | 預設開啟，可在「每分鐘請求上限 (RPM)」設定每分鐘允許的請求數，預設為 15。關閉後不限制請求數。 |

Token 用量歸屬與權限歸屬均提供以下選項：

* **依建立者：** 使用 Webhook 建立者作為歸屬對象。
* **依使用者：** 傳送事件時在請求的 `metadata` 帶入使用者 ID，以該使用者作為歸屬對象，詳見下方[請求內容欄位](zheng-he.md#qing-qiu-nei-rong-lan-wei)。

Token 用量歸屬與權限歸屬可以分別設定，規則與 Agent API 相同，詳見[代指定使用者呼叫](zheng-he.md#dai-zhi-ding-shi-yong-zhe-hu-jiao)。

4. 點擊「建立」完成建立。

> 建立時不需要自行輸入金鑰。Webhook 金鑰由系統產生，會在建立完成後顯示。

### 儲存 Webhook 端點與金鑰 <a href="#chu-cun-webhook-url-yu-keyendpoint" id="chu-cun-webhook-url-yu-keyendpoint"></a>

<figure><img src="../.gitbook/assets/image (64).png" alt=""><figcaption></figcaption></figure>

Webhook 建立完成後，系統會立即顯示：

* **Webhook 端點**
* **Webhook 金鑰**

請在此畫面中複製相關資訊，或點擊「下載 JSON」下載並妥善保存。

> 完整的 Webhook 金鑰只會在建立完成時顯示一次。關閉畫面後，將無法再次查看完整金鑰。確認已完成複製或下載後，再點擊「確認」。

Webhook 金鑰可用來呼叫對應的 Agent，應視為敏感資訊妥善保管，不要放在公開的程式碼、文件或前端頁面中。

### 管理 Webhook

建立完成的 Webhook 會顯示於清單中，可查看其啟用狀態、名稱、建立者、API 金鑰（僅顯示部分字元）與最後修改時間。

* 綠色狀態表示 Webhook 已啟用。
* 點擊清單工具列的篩選，可以依啟用狀態、名稱、建立者或修改日期篩選。
* 將滑鼠移到 Webhook 列上，可開啟「呼叫紀錄」查看外部系統的呼叫情形，並可依狀態、請求時間、名稱、Token 用量歸屬或權限歸屬篩選。
* 有編輯權限時，列上還有「輪替密鑰」、「編輯」與「刪除」。點擊「輪替密鑰」會先跳出確認視窗，提醒「輪替後舊密鑰立即失效，外部呼叫端必須同步更新。」；確認後畫面會顯示新的 Webhook 金鑰，同樣只顯示這一次，請立即複製或下載。
* 點擊 Webhook 名稱，可開啟詳細資訊並查看「請求」與「回應」規格。

### 傳送事件至 Agent

開啟 Webhook 詳細資訊並選擇「請求」，即可查看外部系統傳送事件時所需的資訊。

### 請求設定

* **方法：** `POST`
* **Endpoint：** Webhook 詳細資訊中顯示的完整 Webhook 端點
* **標頭：** `Bearer <Webhook Key>`
* **Content-Type：** `application/json`

請求標頭範例：

```http
Authorization: Bearer <Webhook Key>
Content-Type: application/json
```

Agent 的 MCP 工具需要外部系統提供的值（例如員工編號）時，可以加上選填的 `X-Copilot-Host-Headers` 標頭，格式與 Agent API 相同，詳見 [Agent API 整合 - 帶入自訂的值給 MCP 工具](agent-api-zheng-he.md#dai-ru-zi-ding-de-zhi)。

請求內容範例（詳細資訊頁的範例中，每個欄位都附有註解說明）：

```json
{
  // Unique identifier for the external event. Use a different UUID for each webhook event.
  "event_id": "evt_550e8400-e29b-41d4-a716-446655440000",

  // ID of the Agent session that should receive this event.
  "session_id": "session_12345678-abcd-4321-abcd-1234567890ab",

  // Event type. "incoming" indicates an event sent from an external system to the Agent.
  "type": "incoming",

  // Event content passed to the Agent, such as an order update, notification, or alert.
  "content": "訂單 O-123 已完成付款",

  // Additional information related to the event.
  "metadata": {
    // Required when Access Owner is By assigned user.
    "permission_user_id": "<使用者帳號>",
    // Required when Token Usage Owner is By assigned user.
    "usage_user_id": "<使用者帳號>"
  }
}
```

> 註解僅供說明，實際送出的請求內容須為標準 JSON，請先移除註解。

### 請求內容欄位

| 欄位                            | 說明                                                                                        |
| ----------------------------- | ----------------------------------------------------------------------------------------- |
| `event_id`                    | 外部事件的唯一識別碼，每個事件請使用不同的值，也可用於後續查詢事件處理結果。                                                    |
| `session_id`                  | 接收此事件的 Agent Session 識別碼。                                                                 |
| `type`                        | 訊息類型。傳入 Agent 的事件使用 `incoming`。                                                           |
| `content`                     | 傳送給 Agent 的主要事件內容，例如訂單更新、通知或警示。                                                           |
| `metadata`                    | 與事件相關的附加資訊。                                                                               |
| `metadata.permission_user_id` | 權限歸屬為「依使用者」時必填。本次執行套用這位使用者的權限，這位使用者必須有這個 Agent 的使用權限。                                     |
| `metadata.usage_user_id`      | Token 用量歸屬為「依使用者」時必填。本次執行的 Token 用量與額度計入這位使用者。可填權限歸屬的使用者、Webhook 建立者，或其他有這個 Agent 使用權限的人。 |

`content` 裡也可以寫 `<@使用者 ID>` 標記 AI Studio 的使用者，規則和 Agent API 相同，詳見 [Agent API 整合的「標記使用者」](agent-api-zheng-he.md#biao-ji-shi-yong-zhe)。

### 查看 Webhook 處理結果

Webhook 的處理分為「接受事件」與「查詢結果」兩個階段。

#### 1. 接受事件

外部系統送出 `POST` 請求後，若系統成功接受事件，會回傳 `202 Accepted`：

```json
{
  "event_id": "external-event-uuid",
  "invocation_id": "whi_01HYX...",
  "session_id": "session-uuid",
  "status": "accepted"
}
```

`accepted` 表示系統已成功接收並受理事件，不代表 Agent 已完成處理。

#### 2. 查詢處理狀態

外部系統可使用下列 Endpoint 查詢事件的處理進度：

```http
GET /v1/agent-webhooks/{webhookId}/events/{eventId}
```

處理中的回應範例：

```json
{
  "event_id": "external-event-uuid",
  "invocation_id": "whi_01HYX...",
  "status": "processing"
}
```

`processing` 表示 Agent 正在處理事件。

處理完成的回應範例：

```json
{
  "event_id": "external-event-uuid",
  "invocation_id": "whi_01HYX...",
  "status": "completed",
  "message": {
    "id": "msg_01HYX...",
    "session_id": "session-uuid",
    "type": "outgoing",
    "content": "Agent 回覆內容",
    "created_at": 1757400000
  }
}
```

`completed` 表示 Agent 已完成處理，結果會顯示在 `message` 中。

### 回應欄位

<table data-search="false"><thead><tr><th>欄位</th><th>說明</th></tr></thead><tbody><tr><td><code>event_id</code></td><td>對應原始 Request 的事件識別碼。</td></tr><tr><td><code>invocation_id</code></td><td>系統為本次 Agent 執行產生的識別碼。</td></tr><tr><td><code>session_id</code></td><td>本次事件所屬的 Session 識別碼。</td></tr><tr><td><code>status</code></td><td>目前處理狀態，例如 <code>accepted</code>、<code>processing</code> 或 <code>completed</code>。</td></tr><tr><td><code>message</code></td><td>Agent 完成處理後產生的回覆資訊。</td></tr><tr><td><code>message.id</code></td><td>Agent 回覆訊息的識別碼。</td></tr><tr><td><code>message.type</code></td><td>回覆訊息類型；Agent 送出的訊息為 <code>outgoing</code>。</td></tr><tr><td><code>message.content</code></td><td>Agent 產生的回覆內容。</td></tr><tr><td><code>message.created_at</code></td><td>回覆訊息的建立時間。</td></tr></tbody></table>

### 注意事項

* Webhook 金鑰只會完整顯示一次，建立後請立即複製或下載。
* 不要在公開環境中揭露 Webhook 端點與 Webhook 金鑰。
* 分享 Request、錯誤紀錄或畫面截圖前，請先遮蔽金鑰與驗證資訊。
* 「速率限制」關閉時，仍可能受到系統層級的請求限制。
* 收到 `accepted` 後，應透過查詢 Endpoint 確認後續處理狀態，不要將其視為 Agent 已完成回覆。

## A2A

把 Agent 公開給外部系統，讓對方透過 A2A（Agent-to-Agent）協定發問。建立公開入口後，把「端點」與金鑰交給對方，對方的系統就能直接呼叫這個 Agent。若要讓自己的 Agent 反過來呼叫外部 Agent，請參照 [A2A](../neng-li-zhi-nan/a2a.md)。

> 注意：公開前，系統管理員需先在「系統設定 → 配置」填寫「A2A 對外網址」，詳見[配置 - A2A 對外網址與允許連線的主機](../xi-tong-she-ding-zhi-nan/pei-zhi.md#a2a-dui-wai-wang-zhi-yu-yun-xu-lian-xian-de-zhu-ji)。

### 開啟 A2A 分頁

<figure><img src="../.gitbook/assets/B01-integration-a2a.png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>整合</td><td>Agent 設定頁左側的「整合」圖示</td></tr><tr><td>2</td><td>A2A 分頁</td><td>與 Web App、Agent API、Webhook、Bot 並列</td></tr><tr><td>3</td><td>建立</td><td>替這個 Agent 建立一個對外公開的 A2A 入口。同一個 Agent 可以建立多個入口，例如給不同的合作夥伴各用一組驗證</td></tr><tr><td>4</td><td>⋮ 更多</td><td>查看這個 Agent 所有 A2A 入口合在一起的呼叫紀錄</td></tr><tr><td>5</td><td>已公開的入口</td><td>「端點」就是要交給對方的網址；「版本」是目前上線的發布版本</td></tr></tbody></table>

點擊清單工具列的篩選，可以依啟用狀態、名稱、建立者、端點、版本或修改日期篩選。

### 建立 A2A 公開入口

<figure><img src="../.gitbook/assets/B02-create-public-entry.png" alt=""><figcaption></figcaption></figure>

1. 點擊「建立」。
2. 點擊左下角「自動生成」，讓 AI 先擬好名稱、描述與技能範例，再自行修改。也可以全部手動填寫。
3. 選擇驗證方式。
4. 點擊「建立」，系統會同時發布。選擇 API Key 時，畫面會跳出只顯示一次的金鑰視窗。
5. 把清單上的「端點」與金鑰交給對方。

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">欄位</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>名稱、描述</td><td>對方看到的名稱與介紹，會寫進 Agent Card。描述要寫清楚這個 Agent 能做什麼、不能做什麼，對方的 Agent 會依這段內容判斷要不要找它幫忙。點擊右側地球按鈕可設定多國語言</td></tr><tr><td>2</td><td>技能範例</td><td>左邊是技能代號，右邊是範例提問，最多 5 筆</td></tr><tr><td>3</td><td>驗證方式</td><td>對方呼叫時要帶的憑證，詳見下方「驗證方式」</td></tr><tr><td>4</td><td>自動生成</td><td>讓 AI 依這個 Agent 的工具、知識庫與技能填寫項目 1、2，約需等待 20～30 秒，產生後仍可手動修改</td></tr><tr><td>5</td><td>建立</td><td>建立的同時就會發布，對外立即生效</td></tr></tbody></table>

「自動生成」需要系統管理員先在「系統設定 → 配置」開啟「A2A Agent Card 建議」。未開啟時，視窗上方會顯示「請管理員先到系統設定 → A2A Agent Card 建議開啟此功能。」，開啟後再點擊一次即可。

### 驗證方式

<figure><img src="../.gitbook/assets/B04-authentication-options.png" alt=""><figcaption></figcaption></figure>

| 驗證方式        | 對方呼叫時要帶                                             | 金鑰由誰決定                                |
| ----------- | --------------------------------------------------- | ------------------------------------- |
| API Key     | `x-api-key: <金鑰>` 標頭，或 `Authorization: Bearer <金鑰>` | AI Studio 自動產生，建立時只顯示一次，請立即複製         |
| HTTP Basic  | `Authorization: Basic …`                            | 在表單中自訂帳號與密碼                           |
| HTTP Bearer | 對方身分驗證服務簽發的 JWT                                     | 對方的身分驗證服務；填寫 Issuer 等資訊讓 AI Studio 驗證 |

API Key 放在 `Authorization: Bearer` 時，只認 AI Studio 產生、以 `ais_a2a_` 開頭的金鑰；兩個標頭都帶時，金鑰必須相同，否則會被拒絕。

選擇 HTTP Bearer 時，需填寫 Issuer、JWKS URL、Audience（必填）與 Scopes（選填），請向對方的資安或系統管理員索取。

<figure><img src="../.gitbook/assets/B05-http-bearer-fields.png" alt=""><figcaption></figcaption></figure>

選擇 API Key 並建立後，會跳出「API 金鑰」視窗：

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>金鑰與複製</td><td>點擊右側按鈕複製金鑰。這是唯一一次看得到原文的機會</td></tr><tr><td>2</td><td>提醒</td><td>對方呼叫時要把金鑰放在 <code>x-api-key</code> 標頭</td></tr><tr><td>3</td><td>確認</td><td>點擊後視窗關閉，之後只會顯示「已配置」</td></tr></tbody></table>

### 編輯與更換金鑰

<figure><img src="../.gitbook/assets/B07-edit-key.png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>已配置</td><td>金鑰原文只在建立當下顯示一次，之後只看得到「已配置」。沒有可用的金鑰時會顯示「尚未有可用金鑰」，可點擊「換金鑰」產生新的金鑰</td></tr><tr><td>2</td><td>換金鑰</td><td>產生新金鑰，舊金鑰立刻失效。新金鑰同樣只顯示一次，請馬上交給對方</td></tr><tr><td>3</td><td>啟用</td><td>關閉後外部就呼叫不到，設定與紀錄都會保留</td></tr></tbody></table>

> 金鑰忘了複製怎麼辦：原文無法再查看，只能點擊「換金鑰」產生新的金鑰。舊金鑰會立刻失效，所有使用舊金鑰的系統都要一起更換。

### 版本歷史

修改名稱、描述或技能範例並儲存時，會發布一個新版本；只改驗證方式或啟用狀態不會產生新版本。改錯時可以從版本歷史還原。

<figure><img src="../.gitbook/assets/B08-entry-operations.png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>版本歷史</td><td>查看各版本內容，並可還原</td></tr><tr><td>2</td><td>呼叫紀錄</td><td>只看這個入口的呼叫</td></tr><tr><td>3</td><td>編輯</td><td>修改設定、更換金鑰或關閉「啟用」</td></tr><tr><td>4</td><td>刪除</td><td>刪除後，對方再呼叫會失敗</td></tr></tbody></table>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>版本內容</td><td>這個版本對外公開的 Agent Card 內容</td></tr><tr><td>2</td><td>選取的版本</td><td>點擊即可在左邊查看內容</td></tr><tr><td>3</td><td>當前</td><td>現在對外生效的版本</td></tr><tr><td>4</td><td>還原</td><td>把選取的版本放回草稿並重新發布，對外立即生效</td></tr></tbody></table>

若要刪除某個版本，點擊該版本右上角的「⋮」→「刪除」。刪除後無法復原，「當前」版本無法刪除。

外部系統呼叫時，Agent 會以最後一位發布者的身分執行。這個人失去 Agent 的編輯權限後，重新啟用這個入口時會詢問「這個 A2A 的執行身分已失去 Agent 的編輯權，無法直接重新啟用。要以你的身分重新發布目前的草稿嗎？發布後會自動啟用。」，點擊「發布」後會改用你的身分執行。

### 呼叫紀錄

想知道外部有沒有在使用、用得是否順利，可查看呼叫紀錄。呼叫紀錄有兩個入口：

* 清單右上角「⋮」→「呼叫紀錄」：查看這個 Agent 所有 A2A 入口的紀錄。
* 每一列的「呼叫紀錄」：只看該入口的紀錄。

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">欄位</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>工具列</td><td>調整顯示欄位、重新整理，或篩選紀錄。可依狀態、請求時間、呼叫者、執行時長篩選；從清單右上角「⋮」開啟時，還可依入口名稱篩選。執行時長以秒輸入</td></tr><tr><td>2</td><td>狀態</td><td>處理中、已完成、失敗或拒絕。「拒絕」多半是驗證沒有通過</td></tr><tr><td>3</td><td>呼叫者</td><td>依呼叫方式顯示不同內容：另一個 AI Studio 的 Agent 委派過來時，顯示該 Agent 的名稱（滑鼠移上去可看更多資訊）；用 API Key 呼叫時顯示「API Key」；其他驗證方式顯示對方的帳號或憑證中的識別名稱</td></tr><tr><td>4</td><td>執行時長</td><td>從收到請求到回覆完成的時間</td></tr></tbody></table>

將滑鼠移到某一列，點擊右側的「檢視對話」，可開啟這次呼叫的完整問答：

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>Session／摘要</td><td>切換完整對話或摘要</td></tr><tr><td>2</td><td>對方送來的問題</td><td>外部系統送出的問題內容</td></tr><tr><td>3</td><td>Agent 的回答</td><td>Agent 回覆的內容，下方可查看用量與費用</td></tr><tr><td>4</td><td>下載</td><td>下載這段對話</td></tr></tbody></table>

### A2A 常見問題

<details>

<summary>公開時出現「系統尚未設定對外網址」</summary>

請管理員到「系統設定 → 配置」，在「A2A 對外網址」填入外部連得到的網址。

</details>

<details>

<summary>對方說呼叫被拒絕</summary>

開啟呼叫紀錄查看，狀態為「拒絕」通常是驗證沒有通過：金鑰放錯標頭（API Key 要放在 `x-api-key`，或 `Authorization: Bearer <金鑰>`）、用了已更換的舊金鑰，或入口已停用。

</details>

## Bot <a href="#bot" id="bot"></a>

Bot 讓 Agent 出現在你們平常使用的通訊軟體裡。例如把「設備維修查詢」Agent 接到工廠的 Slack 頻道，同事在頻道輸入「@維修小幫手 3 號機台的異常代碼 E07 是什麼意思」，Agent 就會在同一個討論串回覆，不需要另外開啟 AI Studio。

目前支援以下平台：

* **Slack**
* **Microsoft Teams**
* **LINE**

使用時的運作方式如下：

* 私訊 Bot，或在頻道、群組裡 @Bot，Agent 才會回覆。頻道裡沒有 @Bot 的訊息不會處理。
* Agent 處理期間，平台上會顯示思考中的提示。Teams 的頻道與 LINE 的群組不會顯示，送出後請稍等，不用重複發問。
* Agent 會回在原本的私訊或原本的討論串，並記得這段對話的前文。要換題目時，先傳送「重新開始」清掉前文，在頻道或群組要先 @Bot。Bot 不會回覆這則訊息，直接問下一題即可。「新對話」、`!reset`、`!new` 的效果相同。
* 透過 Bot 的對話，都以**建立這個 Bot 的人**的身分執行，Token 用量也計入建立者。

這一段說明怎麼在 AI Studio 建立與管理 Bot。三個平台各自的設定步驟，以及從準備 Agent 到自動通知的完整案例，請參照 [Bot 整合](bot-zheng-he.md)。

{% hint style="info" %}
使用 Bot 前，請先確認：

* AI Studio 有外部連得到的 HTTPS 網址，Slack、Teams、LINE 才能把訊息送進來。不確定時請洽系統管理員。
* 你有這個 Agent 的編輯權限。
* 你可以在對應的平台建立 App 或官方帳號；沒有權限時，請洽公司的平台管理員協助。
{% endhint %}

### 開啟 Bot 分頁

<figure><img src="../.gitbook/assets/bot-list-active.png" alt=""><figcaption></figcaption></figure>

在 Agent 設定頁點擊左側的「整合」，再選擇「Bot」分頁。

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>Bot</td><td>「整合」裡的「Bot」分頁</td></tr><tr><td>2</td><td>建立</td><td>替這個 Agent 建立一個 Bot</td></tr><tr><td>3</td><td>啟用</td><td>滑鼠移到圖示上，可查看啟用或停用。還沒完成連線設定的 Bot 會顯示「停用：尚未完成連線設定」</td></tr><tr><td>4</td><td>平台</td><td>這個 Bot 接到哪個平台</td></tr><tr><td>5</td><td>最後活動</td><td>Bot 最後一次收到平台訊息的時間，可以用來確認 Bot 有沒有收到訊息</td></tr></tbody></table>

在清單上還可以：

* 點擊 Bot 的名稱，開啟「連線設定」。
* 將滑鼠移到該列上，使用呼叫紀錄、連線設定、編輯與刪除。
* 點擊右上角的「⋮」，選擇「呼叫紀錄」，查看這個 Agent 所有 Bot 的紀錄，詳見下方「查看呼叫紀錄」。

### 建立 Bot <a href="#jian-li-bot" id="jian-li-bot"></a>

建立 Bot 分成兩個階段：先在 AI Studio 建立 Bot，再依「連線設定」視窗的步驟到平台完成設定，並把平台提供的憑證填回 AI Studio。

<figure><img src="../.gitbook/assets/bot-create-slack.png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>名稱</td><td>Bot 在 AI Studio 裡的名稱。接到多個平台時，建議帶上平台名，例如 <code>Equipment Assistant (Slack)</code></td></tr><tr><td>2</td><td>平台</td><td>選擇要接到哪個平台</td></tr><tr><td>3</td><td>建立</td><td>建立 Bot，接著開啟「連線設定」視窗</td></tr></tbody></table>

1. 在「Bot」分頁點擊右上角的「建立」。
2. 輸入名稱。Slack 與 Teams 會用這個名稱當作 App 的預設名稱，太長時可能會被截短；LINE 上顯示的是官方帳號的名稱。
3. 選擇平台。
4. 點擊「建立」，系統會接著開啟「連線設定」視窗。請依選擇的平台，參照下方「各平台的連線步驟」完成設定。

> 注意：平台建立後無法修改。選錯平台時，請刪除後重新建立。

#### 使用連線設定視窗

<figure><img src="../.gitbook/assets/bot-setup-wizard-v2.jpg" alt=""><figcaption></figcaption></figure>

「連線設定」視窗一次顯示一個步驟，各平台的步驟不同，操作方式相同。上圖以 Slack 為例。

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>步驟</td><td>顯示目前在哪一步，點擊步驟名稱可以直接切換</td></tr><tr><td>2</td><td>操作說明</td><td>這一步要在平台上做的事，以及開啟平台或複製設定的按鈕</td></tr><tr><td>3</td><td>平台截圖</td><td>平台畫面的參考圖</td></tr><tr><td>4</td><td>下一步</td><td>前往下一個步驟</td></tr></tbody></table>

中途關閉視窗後，在清單點擊 Bot 名稱即可繼續。

> 注意：
>
> * 輸入憑證後還沒儲存就關閉視窗，剛才輸入的內容不會保留，下次要重新貼上。
> * 憑證貼錯時，視窗會標出需要確認的欄位，請重新複製後再貼上。

#### 各平台的連線步驟 <a href="#ge-ping-tai-de-lian-xian-bu-zhou" id="ge-ping-tai-de-lian-xian-bu-zhou"></a>

每個平台的詳細步驟、使用方式與問題排除，請參照「Bot 整合」：

| 平台              | 需要準備                                          | 詳細步驟                                                |
| --------------- | --------------------------------------------- | --------------------------------------------------- |
| Slack           | 在 Workspace 建立與安裝 App 的權限                     | [接到 Slack](bot-zheng-he.md#jie-dao-slack)           |
| Microsoft Teams | 在 Azure 建立資源，以及在 Teams 上傳自訂應用程式的權限，通常需要 IT 協助 | [接到 Microsoft Teams](bot-zheng-he.md#jie-dao-teams) |
| LINE            | LINE 官方帳號與它的管理權限                              | [接到 LINE](bot-zheng-he.md#jie-dao-line)             |

還沒決定要用哪個平台時，可以先看[三個平台的比較](bot-zheng-he.md#xuan-ping-tai)。

### 管理 Bot

#### 更換憑證

點擊 Bot 名稱或該列的「連線設定」，在「填入憑證」步驟填入新的憑證後儲存。沒有要更換的欄位留空，會沿用原本的憑證。已停用的 Bot 更換憑證後，仍然維持停用。

> 注意：只有 Bot 的建立者或 Agent 管理員，可以更換憑證與修改通知目的地。只有 Agent 編輯權限的人儲存時會被拒絕，請聯絡建立者或管理員處理。

#### 設定通知目的地 <a href="#she-ding-tong-zhi-mu-di-di" id="she-ding-tong-zhi-mu-di-di"></a>

通知目的地是 Bot 可以主動推送訊息的頻道或私訊。設定好之後，排程就能把執行結果傳到這些地方，例如每天早上把良率摘要傳到「生產會報」頻道；也可以在對話中請 Agent 傳送，詳見下方「請 Agent 通知頻道」。每個 Bot 最多可以設定 20 個。

<figure><img src="../.gitbook/assets/bot-edit-destinations.png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>選擇頻道或私訊</td><td>Slack 顯示「從 Slack 選擇頻道或私訊（可多選）」，Teams 與 LINE 顯示「選擇頻道或對話（可複選）」</td></tr><tr><td>2</td><td>加入所選頻道</td><td>把選好的頻道或私訊加到下方清單</td></tr><tr><td>3</td><td>目的地名稱</td><td>建立排程的人會看到這個名稱，同一個 Bot 內不可重複</td></tr><tr><td>4</td><td>傳送測試訊息</td><td>紙飛機圖示，確認訊息送得到</td></tr><tr><td>5</td><td>最近推送</td><td>最近一次推送的結果與時間</td></tr></tbody></table>

1. 先讓對話出現在清單中：
   * **Slack**：在頻道輸入 `/invite @Bot 名稱`，或私訊 Bot 一次。
   * **Teams、LINE**：在頻道或群組 @Bot 一次，或私訊 Bot 一次。
2. 點擊該列的「編輯」。Bot 要先完成連線設定並啟用，才能挑選對話；還沒連線時，可以點擊「前往連線設定」。
3. 選擇頻道或私訊，可以一次選多個，再點擊「加入所選頻道」。
4. 視需要修改目的地的名稱，名稱不可重複。建立排程的人會看到這個名稱。
5. 點擊「傳送測試訊息」，確認訊息送得到。
6. 點擊「儲存」。儲存後再傳送測試訊息，「最近推送」才會留下結果。

頻道在平台上改名後，會顯示「平台上的名稱已變更」，可以選擇「改用新名稱」或「保留原名」。Slack 約一分鐘後重新開啟視窗就會看到，Teams 與 LINE 最多 7 天才會反映；名稱沒更新不影響收發訊息。

設定完成後，到排程的通知設定選擇目的地，詳見[排程](../gong-zuo-zhi-nan/pai-cheng.md#cong-pai-cheng-guan-li-ye-mian-jian-li)。

#### 請 Agent 通知頻道 <a href="#qing-agent-tong-zhi-pin-dao" id="qing-agent-tong-zhi-pin-dao"></a>

設定好通知目的地後，可以在對話中請 Agent 把內容傳到頻道，也可以在排程指令中寫明條件，條件成立時才通知。例如在對話中輸入「把這份異常摘要傳到 @生產會報」，或在排程指令寫「良率低於 95% 時通知 @生產會報」。

1. 在對話或排程指令的輸入框輸入「@」。
2. 在選單中找到「Bot · Bot 名稱」，選擇一個頻道、群組或私訊；要通知這個 Bot 的所有頻道與群組時，選擇「所有頻道」。
3. 寫明要傳送的內容或條件後送出。

> 注意：
>
> * 「所有頻道」不包含私訊。
> * 一次傳送的內容最多 3,000 字。
> * 在 Slack、Teams 與 Bot 對話時，也可以請 Agent 通知，但只能傳到同一個 Bot 的通知目的地。LINE、Web App、Agent API 與 Webhook 不支援。
> * 只有聊天 Agent 可以使用，工作流程 Agent 與 Claw Agent 不支援。

排程指令的用法詳見[排程 - 條件式通知](../gong-zuo-zhi-nan/pai-cheng.md#tiao-jian-shi-tong-zhi)。

#### 查看呼叫紀錄 <a href="#cha-kan-hu-jiao-ji-lu" id="cha-kan-hu-jiao-ji-lu"></a>

Bot 每收到一則訊息、每推送一次通知，都會留下一筆紀錄。Bot 沒有回覆，或排程結果沒有送到時，可以在這裡查出是哪一次、什麼原因。

呼叫紀錄有兩個入口：

* **只看一個 Bot**：將滑鼠移到該列上，點擊「呼叫紀錄」。
* **看這個 Agent 的所有 Bot**：點擊清單右上角的「⋮」，選擇「呼叫紀錄」。已刪除的 Bot 只能從這裡查。

<figure><img src="../.gitbook/assets/bot-call-logs.png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>狀態</td><td>處理中、已完成、失敗或未送出</td></tr><tr><td>2</td><td>請求時間</td><td>收到或送出訊息的時間</td></tr><tr><td>3</td><td>對象</td><td>訊息所在的頻道或私訊</td></tr><tr><td>4</td><td>原因</td><td>失敗或未送出的原因與處理方式</td></tr></tbody></table>

「類型」欄會顯示這筆紀錄是怎麼來的：

| 類型    | 什麼時候出現             |
| ----- | ------------------ |
| 收到訊息  | 有人問 Bot            |
| 排程推送  | 排程在「通知」的「Bot」選了頻道  |
| 依條件通知 | Agent 依指令或對話要求送出通知 |
| 測試訊息  | 點擊「傳送測試訊息」         |
| 連線檢查  | 系統檢查憑證是否有效         |

將滑鼠移到該列上，還可以使用：

* **查看詳情**：列出 AI Studio 與平台之間的每次往來。
* **檢視對話**：查看 Agent 當時的回覆。

> 注意：
>
> * 紀錄不保存訊息文字，只顯示字數。對話本身仍保存在 AI Studio，有權限的人可以從「檢視對話」查看，請告知使用 Bot 的同事。
> * Signing Secret 或 Channel secret 填錯時，平台送來的訊息會直接被拒絕，不會留下紀錄。
> * 紀錄會依[配置 - 稽核日誌保留期](../xi-tong-she-ding-zhi-nan/pei-zhi.md)設定的天數清除。

#### 補上 Slack 權限 <a href="#bu-shang-slack-quan-xian" id="bu-shang-slack-quan-xian"></a>

Slack App 缺少權限時，「編輯」視窗的通知目的地上方會列出缺少的權限與處理步驟。各權限的用途如下：

| 權限                  | 用途                        |
| ------------------- | ------------------------- |
| `app_mentions:read` | 收到頻道裡 @Bot 的訊息            |
| `im:history`        | 讀取私訊內容，缺少時私訊 Bot 不會有反應    |
| `chat:write`        | 發送回覆與排程結果，缺少時 Bot 什麼都送不出去 |
| `channels:read`     | 列出已加入的公開頻道                |
| `groups:read`       | 列出已加入的私人頻道                |
| `users:read`        | 顯示私訊對象的名字，缺少時只顯示使用者 ID    |

1. 開啟 Slack API，選擇這個 App。
2. 到 **OAuth & Permissions → Bot Token Scopes**，加入缺少的權限。
3. 到 **Install App**，重新安裝到 Workspace。
4. 回到 AI Studio，重新開啟「編輯」視窗。私訊對象的名字還沒出現時，再開一次。

重新安裝後 Token 不變，不用重貼憑證。

#### 停用或刪除 Bot

* **停用**：在「編輯」視窗關閉「啟用」，或在清單勾選多個 Bot 後批次停用。停用後 Bot 不會回覆，也不能送通知，設定會保留。
* **重新啟用**：在「編輯」視窗開啟「啟用」，或在清單勾選後批次啟用。還沒完成連線設定的 Bot 不能啟用。憑證與通知目的地都會保留，不用重填；停用期間的訊息不會補答，請同事再問一次。
* **刪除**：點擊該列的「刪除」，或在清單勾選多個 Bot 後批次刪除。刪除後 Bot 不再回覆，用到它的排程推送也會停止，而且無法復原。請先到排程移除用到這個 Bot 的通知目的地，再刪除 Bot。Slack、Teams 或 LINE 上的 App 不會一起刪除，不再使用時請到平台另外處理。

> 注意：同一個平台 App 同時只能有一個啟用中的 Bot。

### Bot 發生錯誤時 <a href="#bot-fa-sheng-cuo-wu-shi" id="bot-fa-sheng-cuo-wu-shi"></a>

Bot 發生錯誤時，請到「呼叫紀錄」查看原因與處理方式，清單的「啟用」圖示不會改變。建立者也會收到標題為「Bot 串接發生錯誤：名稱」的系統通知。同一個 Bot 的同一種錯誤，24 小時內只通知一次。只影響單一頻道的錯誤不會通知，請查看呼叫紀錄。

| 常見的原因                     | 處理方式                                                   |
| ------------------------- | ------------------------------------------------------ |
| 憑證已失效                     | 到「連線設定」重新輸入憑證                                          |
| Slack App 缺少必要權限          | 依上方「補上 Slack 權限」處理                                     |
| LINE 本月推播額度已用完            | 等下個月額度恢復，或升級 LINE 官方帳號的方案                              |
| Bot 不在這個頻道或對話中            | 先把 Bot 加入該頻道或對話                                        |
| 找不到頻道或對話                  | 確認頻道是否已刪除，再重新選擇通知目的地                                   |
| 頻道已封存                     | 改用其他頻道，或在平台解除封存                                        |
| Bot 建立者的用量已達上限或沒有方案       | 請系統管理員調整建立者的[配額](../xi-tong-she-ding-zhi-nan/pei-e.md) |
| Bot 建立者已沒有這個 Agent 的使用權   | 請 Agent 管理者恢復建立者的權限                                    |
| Agent 處理時間過長，或 Agent 執行失敗 | 點擊「檢視對話」，查看 Agent 的執行過程                                |
| 可能已送出，請到頻道確認              | 平台沒有回應，無法確定有沒有送到。請先到頻道查看，再決定要不要重送                      |

在平台上發問的人，遇到問題時會收到以下訊息：

| 使用者收到的訊息                     | 原因與處理                         |
| ---------------------------- | ----------------------------- |
| 目前使用量已達上限，請聯絡此服務的管理者         | Bot 建立者的配額已用完，請洽系統管理員         |
| 此服務目前無法使用這個 Agent，請聯絡此服務的管理者 | Bot 建立者沒有這個 Agent 的使用權限       |
| 這則訊息處理時間過長，請稍後再試             | Agent 執行太久或排隊太久，請稍後再問一次       |
| 目前無法處理這則訊息，請稍後再試             | 其他錯誤。一直出現時，請 Bot 的管理者查看「呼叫紀錄」 |

### Bot 常見問題

<details>

<summary>在頻道裡發問，Bot 沒有回覆</summary>

請依序確認：訊息有 @Bot、Bot 已加入這個頻道、Bot 已啟用。剛才送出的如果是「重新開始」這類指令，Bot 本來就不會回覆。都沒有問題時，請查看該 Bot 的「呼叫紀錄」。有這則訊息的紀錄時，依「原因」處理；沒有紀錄時，代表 Bot 沒有收到訊息，請依「連線設定」的步驟重新檢查平台設定與憑證，各平台要檢查的項目請參照 [Bot 整合 - 問題排除](bot-zheng-he.md#wen-ti-pai-chu)。

</details>

<details>

<summary>通知目的地的清單找不到想要的頻道</summary>

Slack 請先在該頻道輸入 `/invite @Bot 名稱`；Teams 與 LINE 請先在該頻道或群組 @Bot 一次，再重新開啟「編輯」視窗。

</details>

<details>

<summary>LINE 使用者同時收到兩則回覆</summary>

LINE 官方帳號的「自動回應訊息」還開著。請到 LINE 官方帳號的設定關閉。

</details>

<details>

<summary>同事沒有 AI Studio 帳號，也可以問 Bot 嗎？</summary>

可以。Bot 以建立者的身分執行，能私訊 Bot 或在頻道 @Bot 的人都可以發問，Token 用量計入建立者。Agent 會用到內部資料時，請先確認 Bot 所在的頻道裡有哪些人。

</details>

## Token 計量歸屬

透過 Web App、Agent API、Webhook 或 Bot 呼叫 Agent 時，產生的 Token 用量可以決定要計入誰的配額。各整合方式支援的歸屬方式如下：

| 整合方式      | 由開發者負擔 | 由呼叫的使用者負擔 |
| --------- | ------ | --------- |
| Web App   | ✓      | —         |
| Agent API | ✓      | ✓         |
| Webhook   | ✓      | ✓         |
| Bot       | ✓      | —         |

| 方式        | 對應選項 | 說明                                                                                                                                                   |
| --------- | ---- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| 由開發者負擔    | 依建立者 | 所有透過此整合的呼叫，Token 用量都計入建立該 Web App、Agent API、Webhook 或 Bot 的開發者。                                                                                      |
| 由呼叫的使用者負擔 | 依使用者 | 呼叫時在請求中帶入使用者 ID（`metadata.usage_user_id`），Token 用量會計入該使用者的配額。該使用者需要有這個 Agent 的使用權限，帶入方式請參閱[代指定使用者呼叫](zheng-he.md#dai-zhi-ding-shi-yong-zhe-hu-jiao)。 |

> Web App 與 Bot 目前僅支援由開發者負擔，所有透過它們產生的 Token 用量都會計入建立該 Web App 或 Bot 的開發者。

## 透過整合呼叫時委派子 Agent

透過 Web App、Agent API 或 Webhook 呼叫 Agent 時，Agent 只會把工作委派給在「協作」中綁定的子 Agent。沒有綁定任何子 Agent 時，Agent 不會把工作交給其他 Agent。

> 注意：
>
> * 在工作空間一般對話時不受此限制：沒有綁定子 Agent 時，Agent 仍可呼叫使用者自己有權限的 Agent。
> * 原本透過 Web App、Agent API 或 Webhook、在沒有綁定子 Agent 的情況下把工作交給其他 Agent 的整合，升級後會無法委派。請到該 Agent 的「協作」綁定要委派的子 Agent。

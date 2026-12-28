# 整合

## **Web App**

Agent 可以嵌入到網頁中以提供問答服務，如下所示：

<figure><img src="../.gitbook/assets/image (191).png" alt=""><figcaption></figcaption></figure>

若要將 Agent 嵌入網站，請使用此功能產生前端嵌入程式碼。

### 建立 Web App

<figure><img src="../.gitbook/assets/web-app-create-1.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/create-web-app.png" alt=""><figcaption></figcaption></figure>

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

<figure><img src="../.gitbook/assets/image (653).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (654).png" alt=""><figcaption></figcaption></figure>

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

<figure><img src="../.gitbook/assets/agent-api-create-2 (1).jpg" alt=""><figcaption></figcaption></figure>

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

<figure><img src="../.gitbook/assets/agent-api-expired-key.png" alt=""><figcaption></figcaption></figure>

建立完成的 Agent API 會顯示於清單中，可查看其啟用狀態、名稱、建立者、到期日、API 金鑰（僅顯示部分字元）與修改日期。

* 綠色狀態表示 Agent API 已啟用。
* 過了到期日的 Agent API 狀態會變成灰色，滑鼠移到狀態上會顯示「已過期」，這時呼叫會被拒絕。即使原本是停用的，過期後也會顯示「已過期」。
* 點擊清單工具列的篩選，可以依啟用狀態、名稱、建立者、到期日或修改日期篩選。已過期的 Agent API 歸在「停用」。
* 勾選多個 Agent API 後可以批次刪除。沒有刪除權限的項目會略過，確認視窗會列出可以刪除與略過的數量。
* 將滑鼠移到 Agent API 列上，可使用「呼叫紀錄」、「編輯」與「刪除」功能。「呼叫紀錄」可查看這支 Agent API 每次被呼叫的狀態、請求時間與使用者，並可依狀態、請求時間、名稱、Token 用量歸屬或權限歸屬篩選。

### 複製 Endpoint

Endpoint 是 Agent API 的服務入口位置（URL）。系統會將 API 請求送往此位置以執行對應的功能。請依使用情境選擇正確的 Endpoint（例如測試環境或正式環境），避免將請求送往錯誤環境或導致連線失敗。

<figure><img src="../.gitbook/assets/image (199).png" alt=""><figcaption></figcaption></figure>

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

<figure><img src="../.gitbook/assets/image (647).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (648).png" alt=""><figcaption></figcaption></figure>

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

## Bot

把 Agent 接到 Slack、Microsoft Teams 或 LINE，同事在平常使用的通訊軟體裡私訊 Bot 或 @Bot，就能向 Agent 發問。排程的執行結果也可以透過 Bot 傳到指定的頻道。建立方式、管理與常見錯誤請參照 [Bot](bot.md)；各平台的設定步驟請參照[接到 Slack](slack-bot.md)、[接到 Microsoft Teams](teams-bot.md) 或[接到 LINE](line-bot.md)。想看完整案例，請參照[通訊平台 Bot：設備維修助手](tong-xun-bot.md)。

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

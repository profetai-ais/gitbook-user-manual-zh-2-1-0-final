# AI Studio Copilot

<figure><img src="../.gitbook/assets/image (586).png" alt=""><figcaption></figcaption></figure>

AI Studio Copilot 是系統內建的產品助手，可協助查詢功能與操作方式、規劃 Agent 解決方案、排查使用問題，以及評估需求是否適合使用 AI Studio 或 AutoML。

Copilot 會依照問題類型查找對應的產品文件、能力資料與已知問題，再整理成可執行的說明。若現有資料不足以確認，Copilot 會進一步詢問必要資訊，或明確提示需由管理者或顧問協助確認。

> Copilot 提供操作指引、診斷與建議，不會直接替使用者修改系統設定或執行變更。

## 開啟 Copilot

<figure><img src="../.gitbook/assets/image (587).png" alt=""><figcaption></figcaption></figure>

1. 點擊系統畫面右下角的藍色 **Copilot** 圖示。
2. 在對話框中以自然語言輸入問題。
3. 若問題與特定頁面、Agent 或錯誤有關，請一併提供所在功能、操作目的或完整錯誤訊息，以取得更精確的回答。

## 可以詢問哪些問題

Copilot 會依提問內容選擇合適的處理方式。建議一次聚焦一個主要問題，讓回答更容易直接套用。

### 功能與操作查詢

適合詢問功能用途、操作位置、設定流程、權限與前置條件，也可比較不同功能的差異。

例如：

* 如何將 Skill 掛載到 Agent？
* Knowledge Base 與 DB MCP Tool 有什麼差異？
* 要在哪裡設定 Agent 的 Memory？
* Canvas 是什麼？要如何開啟？
* 使用某項功能需要什麼權限？

Copilot 會依產品手冊整理操作步驟；文件中有對應畫面時，也可能一併提供截圖與來源，方便對照實際介面。

### 解決方案建議

當使用者描述想達成的目標時，Copilot 可協助判斷適合使用哪些功能，並整理建議的組合方式、設定順序、必要條件與限制。

例如：

* 我想建立一個能讀取公司 SOP 並回答問題的 Agent，應該使用哪些功能？
* 我想讓 Agent 自動判斷問題類型，再交給不同的專責 Agent 處理，該怎麼設計？
* 我需要查詢資料庫中的精確紀錄，應該使用 Knowledge Base 還是 MCP Tool？

若需求資訊不足，Copilot 可能會先詢問資料類型、使用環境、現有設定或外部整合需求；若目前沒有足夠的產品依據，也會明確說明，而不會自行拼湊未經確認的功能組合。

### 問題診斷

適合處理錯誤訊息、功能無法使用、按鈕未顯示、執行失敗或結果異常等情況。

例如：

* 為什麼我看不到某個功能或按鈕？
* Workflow 執行失敗，可以怎麼檢查？
* API Tool 出現 `401 Unauthorized` 該怎麼處理？
* Agent 沒有查到 Knowledge Base 裡的內容，可能是哪裡有問題？

Copilot 會先比對已知問題與產品文件，再提供可能原因及處理步驟。若找到對應的 Known Issue，回答可能包含問題編號、預期行為、目前行為與可用的暫時處理方式；若涉及帳號狀態、權限或即時環境資訊，則會提示交由管理者或相關人員確認。

### 需求可行性與產品選擇

適合詢問某項需求能否實現、應使用 AI Studio 或 AutoML、是否為原生能力，以及是否需要外部系統配合。

例如：

* 這個需求應該使用 AutoML 還是 AI Studio？
* AI Studio 能否串接公司現有的資料庫或 API？
* 這個流程可以只靠 Agent 完成，還是需要 MCP Tool 或其他外部系統？
* 我想將文件問答、資料查詢與外部操作整合在同一個流程中，是否可行？

回答會依需求提供可行性判斷、判斷原因、建議的實作方式、需先確認的前提，以及下一步建議。若核心能力不在目前確認的產品範圍內，Copilot 會標示需進一步與顧問確認。

## 如何提供更完整的資訊

提供的背景越明確，Copilot 越容易找到正確的文件或問題範圍。

| 問題類型      | 建議提供的資訊                                                   |
| --------- | --------------------------------------------------------- |
| **操作問題**  | 所在模組或頁面、想完成的操作、目前已做到哪一步。                                  |
| **錯誤診斷**  | 完整錯誤代碼與訊息、發生頁面、觸發操作、預期結果與實際結果。請保留錯誤原文。                    |
| **方案規劃**  | 想達成的目標、資料形式、目前已有的 Agent／Knowledge Base／Tool，以及是否需要串接外部系統。 |
| **可行性評估** | 需求範圍、必要功能、既有資料、外部系統與 API 狀況，以及預期的輸出或判斷標準。                 |

若關鍵條件不足，Copilot 通常會先提出少量必要問題。補充資訊後，可在同一段對話中繼續詢問。

## 遇到錯誤時詢問 Copilot

當 Agent 回覆失敗並顯示錯誤訊息時，可以直接請 Copilot 協助分析原因，不需要自行複製錯誤訊息。

> 注意：
>
> * 每次點擊詢問按鈕都會開啟新的 Copilot 對話。若 Copilot 正在回答其他問題，系統會先詢問是否中斷目前的回答。
> * Copilot 的建議僅供參考，有些錯誤（例如登入逾時、權限不足或系統異常）仍需向管理員或技術支援確認。

### 對話時遇到錯誤

<figure><img src="../.gitbook/assets/image (584).png" alt=""><figcaption></figcaption></figure>

1. 將滑鼠移到錯誤訊息上。
2. 點擊詢問按鈕，畫面右側會開啟 Copilot，並自動帶入你原本的問題與錯誤訊息。
3. Copilot 會分析可能的原因並提供處理建議。
4. 閱讀建議後，回到對話空間依建議調整後再試一次。

> 注意：
>
> 此功能也適用於 Agent 設定頁的調試預覽。

### 畫面上方的錯誤提示

儲存、刪除等操作失敗時，錯誤提示會出現在畫面上方中央，詳見[AI Studio 介面基礎介紹 - 提示訊息](../ru-men-zhi-nan/ji-chu-jie-mian-jie-shao.md#ti-shi-xun-xi)。

<figure><img src="../.gitbook/assets/ask-copilot-error-final.jpg" alt=""><figcaption></figcaption></figure>

1. 在錯誤提示上點擊「Ask Copilot」，畫面右側會開啟 Copilot，並自動帶入你原本的問題與錯誤訊息。
2. Copilot 會分析可能的原因並提供處理建議。
3. 閱讀建議後，回到原始畫面依建議調整後再試一次。

> 注意：錯誤提示會停留 10 秒，比一般提示訊息的 5 秒更久，方便點擊「Ask Copilot」；滑鼠移到提示上時會暫停倒數。

### MCP 伺服器離線

<figure><img src="../.gitbook/assets/image (585).png" alt=""><figcaption></figcaption></figure>

1. 將滑鼠懸停至離線狀態 MCP 伺服器上。
2. 點擊資訊按鈕。
3. 點擊詢問按鈕，畫面右側會開啟 Copilot，並自動帶入你原本的問題與錯誤訊息。
4. Copilot 會分析可能的原因並提供處理建議。
5. 閱讀建議後，回到 MCP 依建議調整後再試一次。

### 工作管理執行錯誤

<figure><img src="../.gitbook/assets/image (589).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (590).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (591).png" alt=""><figcaption></figcaption></figure>

1. 選擇帶有錯誤狀態的 Task。
2. 點擊資訊按鈕。
3. 點擊詢問按鈕，畫面右側會開啟 Copilot，並自動帶入你原本的問題與錯誤訊息。
4. Copilot 會分析可能的原因並提供處理建議。
5. 閱讀建議後，回到該步驟依建議調整後再試一次。

## 注意事項

* Copilot 的回答以目前可取得的產品文件、能力資料與已知問題為依據；未記載的能力不會直接視為已支援。
* 資料庫、外部 API 或 MCP 整合必須先具備可連線的服務、適當權限、驗證資訊與清楚的資料格式。
* 與個人帳號、Workspace 權限或即時系統狀態有關的問題，可能仍需要管理者查核。
* 價格、SLA、Roadmap、特定版本限制、法規遵循與正式承諾，需以官方資訊或顧問確認結果為準。
* 複雜或高風險需求建議先收斂範圍進行 POC，再依驗證結果決定是否擴大導入。
* AI Studio Copilot 使用 Workforce 執行名額；當 Workforce 名額皆在使用中時，請求可能先進入排隊，待名額釋出後再開始處理。

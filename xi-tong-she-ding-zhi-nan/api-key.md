# API 金鑰

## 簡介

API 金鑰可讓使用者建立專屬金鑰，供外部系統呼叫 AI Studio 支援的開放式 API。透過 API 金鑰，外部程式、整合服務或第三方工具不需要使用帳號密碼登入，即可依照金鑰所綁定的使用者身分進行 API 呼叫。使用者可以在此建立新的 API 金鑰，並開啟 API 文件查看可使用的 API 規格。

<figure><img src="../.gitbook/assets/image (75).png" alt=""><figcaption></figcaption></figure>

每一組 API 金鑰都會綁定到建立該金鑰的使用者，系統會依據該使用者的權限判斷可存取的 API 範圍。

{% hint style="info" %}
API 金鑰的入口位於「系統設定 → API 金鑰」，僅 AI Studio 管理員可以使用；AI Studio 領域使用者與 AI Studio 使用者無法建立 API 金鑰。原本位於右上角頭像選單的入口已移除。
{% endhint %}

## API 金鑰設定

開啟 API 金鑰後，點擊生成按鈕即可生成一組金鑰。

<figure><img src="../.gitbook/assets/image (76).png" alt=""><figcaption></figcaption></figure>

> 注意：API 金鑰建立後，完整金鑰內容只會顯示一次。基於安全性考量，系統不會再次顯示完整金鑰，也無法協助查回原始金鑰。若金鑰遺失，請刪除原金鑰後重新建立。\
> 每位使用者最多可建立 1 組 API 金鑰，如需產生新的 API 金鑰，請先刪除原先的 API 金鑰後再重新生成。

### 管理 API 金鑰

建立 API 金鑰後，使用者可以查看自己建立的所有金鑰。為保護金鑰安全，清單中只會顯示遮罩後的金鑰格式，例如：

```
gak_abc*******xyz
```

停用或刪除 API 金鑰後，外部系統將無法再使用該金鑰進行 API 呼叫。若金鑰已設定到期日，系統會在到期後自動使該金鑰失效。

> 注意：請勿將 API 金鑰暴露於公開環境，例如前端程式碼、公開的 Git 儲存庫或未受保護的文件中。若懷疑 API 金鑰已外洩，請立即停用或刪除該金鑰，並重新建立新的 API 金鑰。

## API 文件

<figure><img src="../.gitbook/assets/image (77).png" alt=""><figcaption></figcaption></figure>

在 API 文件區塊中，使用者可按下「開啟 API 文件」。API 文件會顯示可使用的 API 規格，並可透過 Swagger UI 介面查看 API 路徑、參數與測試請求。

> 注意：API 文件上方的「Servers」預設是這個環境對外開放的網址（結尾為 `/public/kits`）。在文件頁直接試打 API 時會送到這個網址，請帶入 API 金鑰；外部系統呼叫時也請使用這個網址。

> 注意：部分 API 需要帶入知識庫識別碼（`kbId`）或資料集識別碼（`datasetId`）。這些識別碼可在對應項目的編輯視窗中查看與複製，詳見 [管理知識庫－查看與複製知識庫識別碼](../zhi-shi-ku-zhi-nan/guan-li-zhi-shi-ku.md#cha-kan-yu-fu-zhi-zhi-shi-ku-id)。

## 使用紀錄

<figure><img src="../.gitbook/assets/image (79).png" alt=""><figcaption></figcaption></figure>

切換至使用紀錄分頁後，使用者可以查看 API 金鑰的使用紀錄。使用紀錄可協助使用者追蹤外部系統的呼叫狀況，並確認是否有異常請求。使用者也可以依日期區間查詢指定期間內的 API 呼叫紀錄。

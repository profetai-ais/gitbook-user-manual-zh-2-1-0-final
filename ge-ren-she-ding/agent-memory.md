# 個人化

## 簡介

個人化是一項讓 Agent 能在後續互動中「記住」並「延續使用」關鍵資訊的功能，用來提升對話的連貫性與任務處理效率。當使用者在互動過程中提供偏好、背景資料、常用設定、專案脈絡或固定格式等資訊時，系統可將這些內容整理為可重用的記憶，讓 Agent 在之後的對話中自動參照，減少重複說明與來回確認。

例如，使用者常用的稱呼、語氣風格、輸出格式（條列/表格/段落）、常處理的產品或專案名稱，以及需要長期維持一致的規範等，都可以作為記憶被保留並在適當時機套用。

記憶功能的入口在右上角頭像的「個人化」分頁。

<figure><img src="../.gitbook/assets/image (638).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (639).png" alt=""><figcaption></figcaption></figure>

### 關於您

添加個人訊息，能讓 Agent 生成更個人化的回覆。

<figure><img src="../.gitbook/assets/image (238).png" alt=""><figcaption></figcaption></figure>

### 記憶

記憶分為「儲存記憶」與「參考記憶」。

<figure><img src="../.gitbook/assets/image (239).png" alt=""><figcaption></figcaption></figure>

* **儲存記憶**：開啟時，允許 Agent 儲存記憶。
* **參考記憶**：開啟時，允許 Agent 在回應時引用記憶庫裡的記憶。

## 管理記憶

管理記憶的入口在「管理」按鈕，視窗分為「個人」與「Agent」兩個分頁。

<figure><img src="../.gitbook/assets/image (640).png" alt=""><figcaption></figcaption></figure>

### 個人

當參考記憶的功能開啟時，儲存在此的記憶能被所有 Agent 調用。個人記憶條目最多可儲存 50 條記憶。

> Note：當超過儲存上限時，系統將自動刪除使用頻率最低的記憶條目。

> 注意：個人記憶只保存跟你這個人有關的資訊，例如偏好、背景與常用格式。步驟順序、判斷規則、SOP 這類「事情怎麼做」的流程內容，不會存成個人記憶，而是從對話中萃取成該 Agent 的記憶，詳見 [記憶](../agent-zhi-nan/ji-yi.md)。

<figure><img src="../.gitbook/assets/image (641).png" alt=""><figcaption></figcaption></figure>

### Agent

當參考記憶的功能開啟時，Agent 能調用屬於自己的記憶庫內的記憶。每位 Agent 最多可儲存 50 條記憶條目。

> Note：當超過儲存上限時，系統將自動刪除使用頻率最低的記憶條目。

<figure><img src="../.gitbook/assets/image (642).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (643).png" alt=""><figcaption></figcaption></figure>

### 單筆與 Note

「個人」與「Agent」分頁裡都再分成「單筆」與「Note」：

* **單筆**：一筆一筆的記憶。
* **Note**：較長的筆記，每則以一張卡片顯示，卡片上有儲存時間，展開「摘要」可以查看內容。打開視窗時，Note 卡片預設為展開。

### 手動新增記憶或 Note <a href="#shou-dong-xin-zeng-ji-yi-huo-note" id="shou-dong-xin-zeng-ji-yi-huo-note"></a>

不用等 Agent 在對話中記住，也可以自己把要記的內容加進來。例如把「報告金額一律以新台幣千元為單位」加進個人記憶，之後每個 Agent 都會參考。

1. 在管理記憶視窗選擇「個人」或「Agent」分頁；在「Agent」分頁要先選擇 Agent。
2. 切換到「單筆」或「Note」。
3. 點擊「＋」。在「單筆」會開啟「新增記憶」，在「Note」會開啟「新增 Note」。
4. 在「內容」輸入要記住的內容，點擊「儲存」。

> 注意：
>
> * 新增記憶的內容最多 500 字。
> * 新增記憶時，系統會先做內容安全檢查。內容可能影響 AI 的行為或規則時，會顯示「內容可能影響 AI 的行為或規則，無法儲存為記憶，請修改後再試。」；檢查暫時無法使用時，會顯示「內容安全檢查暫時無法使用，請稍後再試。」，這兩種情況都不會儲存。
> * 在「Agent」分頁新增時，只能加到你有使用權限的 Agent。

![管理個人化記憶：分頁與新增](../.gitbook/assets/30-personalized-memory-tabs-add.png)

![新增個人化記憶](../.gitbook/assets/30-personalized-memory-add-dialog.png)

## 記憶的儲存方法

<figure><img src="../.gitbook/assets/image (644).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (645).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (646).png" alt=""><figcaption></figcaption></figure>

1. 請確認使用記憶功能前已開啟「儲存記憶」。
2. 在對話的介面選擇對話的 Agent，並輸入想記憶的內容。
3. 記憶成功後，Agent 會提示可以到「個人化 → 記憶管理」查看記憶。

也可以在管理記憶視窗自己新增，請參照[手動新增記憶或 Note](agent-memory.md#shou-dong-xin-zeng-ji-yi-huo-note)。

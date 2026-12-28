# 排程

## 簡介

<figure><img src="../.gitbook/assets/image (700).png" alt=""><figcaption></figcaption></figure>

Agent 設定頁面中的排程，會列出你為目前這個 Agent 建立的排程。內容與[排程管理頁面](../gong-zuo-zhi-nan/pai-cheng.md)相同，只是已經自動篩選為目前的 Agent，讓使用者在編輯 Agent 時就能直接查看與管理它的排程，不需要另外切換到排程管理頁面搜尋。

排程清單只會顯示你自己建立的排程。即使你是這個 Agent 的管理員，也看不到其他人為這個 Agent 建立的排程；只有 AI Studio 管理員可以看到所有人的排程。如需查看或管理他人建立的排程，請洽 AI Studio 管理員協助，或自行為這個 Agent 另外建立排程。

## 可以做的事

* **查看排程**：瀏覽這個 Agent 的排程清單與狀態。
* **新增排程**：建立流程與排程管理頁面相同，差別在於 Agent 已固定為目前的 Agent，不能另外選擇其他 Agent。詳細步驟請參考[排程 - 從排程管理頁面建立](../gong-zuo-zhi-nan/pai-cheng.md#cong-pai-cheng-guan-li-ye-mian-jian-li)。
* **查看日誌**：進入排程詳細頁面查看每次執行的紀錄與結果，說明請參考[排程 - 查看日誌](../gong-zuo-zhi-nan/pai-cheng.md#cha-kan-ri-zhi)。

編輯排程時有未儲存的修改，回到排程清單、切換到 Agent 的其他設定項目或返回前，會先詢問是否儲存，詳見[AI Studio 介面基礎介紹 - 離開前確認未儲存的變更](../ru-men-zhi-nan/ji-chu-jie-mian-jie-shao.md#li-kai-qian-que-ren-wei-chu-cun-de-bian-geng)。

## 用 Bot 發送排程通知 <a href="#bot-tong-zhi" id="bot-tong-zhi"></a>

Agent 已接上 Slack、Microsoft Teams 或 LINE 的 Bot 時，排程可以把結果送到頻道、群組或私訊：

* **每次執行都送**：在排程「通知」的「Bot」選擇通知目的地。
* **條件成立才送**：在指令寫明條件，並用 `@` 選擇通知目的地，例如良率低於 95% 才通知產線。

選單只會列出已加入 Bot「通知目的地」的對話。設定步驟與可複製的指令，請參考[通訊平台 Bot - 每天自動檢查良率](tong-xun-bot.md#liang-lv-tong-zhi)。

{% hint style="info" %}
排程的執行模式、週期設定、執行上限與通知等完整說明，請參考 [排程指南](../gong-zuo-zhi-nan/pai-cheng.md)。
{% endhint %}

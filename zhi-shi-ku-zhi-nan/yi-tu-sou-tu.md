# 以圖搜圖

## 功能簡介

知識庫除了文件，也可以存放圖片。圖片上傳後，可以用「一張圖片」找出知識庫中外觀相似的圖片，也可以用「一段文字描述」找出符合描述的圖片。

## 選擇支援圖片的嵌入模型

建立知識庫時，「嵌入模型」須選擇標示為 **multimodal embedding** 的模型，才能使用圖片搜尋。標示為 **embedding** 的模型僅支援文字。

<figure><img src="../.gitbook/assets/fig1_model.png" alt=""><figcaption></figcaption></figure>

| 項目 | 說明                                                                                                     |
| -- | ------------------------------------------------------------------------------------------------------ |
| 1  | 標示 multimodal embedding 的模型支援圖片，例如 gemini-embedding-2-image、gemini-embedding-2-preview。實際可選的模型依系統設定而定。 |

## 上傳圖片

進入知識庫後，點選左側「數據集」。

<figure><img src="../.gitbook/assets/fig2_menu.png" alt=""><figcaption></figcaption></figure>

| 項目 | 說明             |
| -- | -------------- |
| 1  | 點擊「新增」         |
| 2  | 選擇「從裝置」，開啟上傳視窗 |

### 步驟 1：選擇檔案

<figure><img src="../.gitbook/assets/fig3_step1.png" alt=""><figcaption></figcaption></figure>

| 項目 | 說明                                               |
| -- | ------------------------------------------------ |
| 1  | 將圖片拖放至此區域，或點擊「選擇檔案」。單次最多可上傳 100 個檔案，總大小上限 300 MB |
| 2  | 已選擇的檔案                                           |
| 3  | 點擊「下一步」                                          |

### 步驟 2：處理方式

<figure><img src="../.gitbook/assets/fig4_step2.png" alt=""><figcaption></figcaption></figure>

| 項目 | 說明                                  |
| -- | ----------------------------------- |
| 1  | 選擇「自動」。上傳圖片請使用「自動」                  |
| 2  | 選擇模型，系統會用此模型為每張圖片產生文字描述             |
| 3  | 點擊「下一步」。選擇「自動」時會略過步驟 3「預覽」，直接進入步驟 4 |

### 步驟 4：送出

<figure><img src="../.gitbook/assets/fig5_step4.png" alt=""><figcaption></figcaption></figure>

| 項目 | 說明                  |
| -- | ------------------- |
| 1  | 確認檔案名稱與預估的 TOKEN 用量 |
| 2  | 點擊「上傳」              |

### 上傳完成

<figure><img src="../.gitbook/assets/fig6_list.png" alt=""><figcaption></figcaption></figure>

| 項目 | 說明                                 |
| -- | ---------------------------------- |
| 1  | 處理完成後，狀態顯示綠色勾號，「描述」欄會顯示系統自動產生的圖片描述 |

## 用圖片搜尋

進入知識庫後，點選左側「測試」。

<figure><img src="../.gitbook/assets/fig7_query.png" alt=""><figcaption></figcaption></figure>

| 項目 | 說明               |
| -- | ---------------- |
| 1  | 點擊迴紋針圖示，上傳要查詢的圖片 |
| 2  | 上傳的圖片會顯示在輸入框中    |
| 3  | 點擊「查詢」           |

<figure><img src="../.gitbook/assets/fig8_image_result.png" alt=""><figcaption></figcaption></figure>

| 項目 | 說明                |
| -- | ----------------- |
| 1  | 本次檢索的摘要，包含召回筆數與耗時 |
| 2  | 召回結果，依相似度由高到低排列   |
| 3  | 相似度分數，越接近 1 表示越相似 |

範例：以一張 BMW 休旅車的照片查詢，前三名皆為 BMW 車款（0.85、0.83、0.81），其他品牌的車款分數約在 0.76～0.78。

## 用文字搜尋圖片

在輸入框輸入文字描述後點擊「查詢」，即可找出符合描述的圖片。

<figure><img src="../.gitbook/assets/fig9_text_result.png" alt=""><figcaption></figcaption></figure>

| 項目 | 說明                  |
| -- | ------------------- |
| 1  | 最近檢索紀錄，點選可再次查看當次的結果 |
| 2  | 符合描述的圖片及相似度分數       |

範例：輸入「白色休旅車」，第一名為白色 Tesla 休旅車的圖片（tesla x.jpg，0.67）。

## 注意事項

* **圖片搜圖片與文字搜圖片的分數範圍不同。** 以本章範例而言，圖片搜尋的結果約在 0.76～0.85，文字搜尋約在 0.48～0.67。設定相似度門檻時，請依實際的查詢方式分別測試，不要沿用同一個數值。
* **外觀相近的其他類別也可能出現在結果中。** 例如以 BMW 照片查詢時，其他品牌的休旅車分數也有 0.76～0.78，請以排序先後與分數差距判斷。
* 分數會因嵌入模型與知識庫內容而不同，本章數值僅供參考。

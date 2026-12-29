---
description: 工作管理用於集中管理與追蹤 Agent 執行中的各項工作（Jobs），清楚掌握每個工作的狀態、責任歸屬與進度變化。
---

# 工作管理

## 簡介

![工作管理清單總覽](../.gitbook/assets/01-job-management-overview.png)

當使用者提出需求後，系統會將其拆解為可執行的工作項目，並在 Job Manager 中建立對應的 Task；每個 Task 會包含清楚的 Job、描述、目前狀態（例如：待處理、進行中、已完成、失敗/需介入）、建立與更新時間、相關輸入與產出、以及必要的執行紀錄，方便使用者回溯與核對。

### 可查看的紀錄範圍

工作管理顯示的紀錄會依帳號角色而不同：

* **AI Studio 管理員**：可查看所有使用者的工作紀錄。
* **AI Studio 領域使用者**：只能查看自己的工作紀錄。

## 篩選工作

<figure><img src="../.gitbook/assets/job-filter-2.jpg" alt=""><figcaption></figcaption></figure>

工作很多時，可以用篩選縮小範圍，例如只看今天失敗的工作，或找出執行超過 10 分鐘的工作。

<table data-search="false"><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>篩選</td><td>開啟篩選面板</td></tr><tr><td>2</td><td>篩選欄位</td><td>選擇要用哪個欄位篩選，詳見下方表格</td></tr><tr><td>3</td><td>篩選條件</td><td>選好欄位後，在這裡輸入或選擇條件</td></tr></tbody></table>

| 欄位      | 說明                                                         |
| ------- | ---------------------------------------------------------- |
| 名稱      | 輸入工作名稱                                                     |
| 建立者     | 選擇建立工作的使用者                                                 |
| 狀態      | 待處理、處理中、已暫停、完成或失敗，一次選一種                                    |
| 執行時長（秒） | 輸入執行時間的範圍，可以只填最小值或最大值，也可以輸入小數。例如最小值填 600，就能找出執行超過 10 分鐘的工作 |
| 建立日期    | 選擇工作建立的日期範圍                                                |

## 任務狀態介紹

狀態（Status）總共有 8 種：

<table><thead><tr><th width="224">狀態名稱</th><th>說明</th></tr></thead><tbody><tr><td>PENDING</td><td>已建立，等待進入佇列/尚未派送</td></tr><tr><td>QUEUED</td><td>已在佇列中等待執行</td></tr><tr><td>RUNNING</td><td>執行中</td></tr><tr><td>SUCCEEDED</td><td>成功完成</td></tr><tr><td>FAILED</td><td>執行失敗</td></tr><tr><td>STOPPED</td><td>被停止（中止）</td></tr><tr><td>CANCELED</td><td>被取消</td></tr><tr><td>PAUSED</td><td>暫停中</td></tr></tbody></table>

## Job 頁面說明

點擊想要查看的 Task 名稱可打開彈出視窗瀏覽底下的 Job。

![Job 視窗中的重做、繼續與詳細資訊操作](../.gitbook/assets/02-job-actions-retry-start-details-v2.png)

![Job 視窗中的暫停與取消操作](../.gitbook/assets/03-job-actions-pause-cancel.png)

<table><thead><tr><th width="101">項目</th><th width="177">名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>重做</td><td>重新執行 Job</td></tr><tr><td>2</td><td>繼續</td><td>繼續 Job 的工作進度</td></tr><tr><td>3</td><td>詳細資訊</td><td>查看詳細資訊</td></tr><tr><td>4</td><td>暫停</td><td>暫停 Job 的工作進度</td></tr><tr><td>5</td><td>取消</td><td>取消這個 Job 的工作任務</td></tr></tbody></table>

> 注意：清單中的建立者欄位會顯示完整的使用者名稱。

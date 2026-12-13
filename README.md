# 交易隔離等級與異常 Isolation Levels

兩個並行交易的逐步交錯編輯器 + 真實執行引擎（版本儲存、X 鎖排隊、MVCC 快照），在 Read Uncommitted / Read Committed / Repeatable Read / Serializable 下演示五種異常。

## 功能
- 預設情境：髒讀、不可重複讀、幻讀、遺失更新、寫偏斜；步驟可自由編輯（read/write/scan >=/insert/commit/abort）
- 逐步或全部執行；即時顯示資料表（已提交/未提交值）、X 鎖持有者、交易讀/寫集合
- 異常偵測器由執行紀錄推導（非預設標籤）；四等級並排比較同一情境

## 模型
RU 讀最新版本；RC 讀最新已提交；RR 交易開始快照 + first-committer-wins 寫衝突中止（近 PostgreSQL RR；InnoDB 用鎖+間隙鎖，機制不同）；Serializable 再加 commit 時讀集合驗證（SSI 式簡化）。寫入在所有等級取 X 鎖，被擋步驟排隊於鎖釋放後重試。

## 注意（簡化）
單值列、`>=` 謂詞掃描、無死鎖偵測、絕對值寫入。各 DB 產品同名等級保證不完全相同，教育用途。

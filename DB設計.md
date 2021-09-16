# テーブル設計

## テーブル詳細

### arxiv_queries
- 論文の検索キーワードを保存


| No  | 論理名        | 物理名         | データ型   | PK  | UK  | FK  | Not Null | デフォルト | 備考                           |
| --- | ------------- | -------------- | ---------- | --- | --- | --- | -------- | ---------- | ------------------------------ |
| 1   | ArxivクエリID | arxiv_query_id | Integer    | y   |     |     |          |            |                                |
| 2   | Arxivクエリ   | arxiv_query    | VCHAR(255) |     | y   |     | y        |            |                                |
| 3   | 有効フラグ    | is_active      | Bool       |     |     |     | y        | True       | 検索時に使用するかどうかを判定 |
| 4   | 作成日時      | created_at     | Date       |     |     |     | y        |            |                                |
| 5   | 更新日時      | updated_at     | Date       |     |     |     | y        |            |                                |
### papers
- 論文の概要とPDFリンクを保存

| No  | 論理名        | 物理名         | データ型   | PK  | UK  | FK  | Not Null | デフォルト | 備考                           |
| --- | ------------- | -------------- | ---------- | --- | --- | --- | -------- | ---------- | ------------------------------ |
| 1   | ArxivクエリID | arxiv_query_id | Integer    | y   |     |     |          |            |                                |
| 2   | Arxivクエリ   | arxiv_query    | VCHAR(255) |     | y   |     | y        |            |                                |
| 3   | 有効フラグ    | is_active      | Bool       |     |     |     | y        | True       | 検索時に使用するかどうかを判定 |
| 4   | 作成日時      | created_at     | Date       |     |     |     | y        |            |                                |
| 5   | 更新日時      | updated_at     | Date       |     |     |     | y        |            |                                |

### papers
- 論文の概要とPDFリンクを保存

| No  | 論理名           | 物理名         | データ型 | PK  | UK  | FK                           | Not Null | デフォルト | 備考 |
| --- | ---------------- | -------------- | -------- | --- | --- | ---------------------------- | -------- | ---------- | ---- |
| 1   | 論文ID           | paper_id       | Integer  | y   |     |                              |          |            |      |
| 2   | 概要             | abstract       | Text     |     | y   |                              | y        |            |      |
| 3   | 概要（日本語訳） | abstract_jp    | Text     |     | y   |                              |          |            |      |
| 4   | PDFリンク        | pdf_link       | Text     |     |     |                              | y        |            |      |
| 5   | ArxivクエリID    | arxiv_query_id | Integer  |     |     | arxiv_queries.arxiv_query_id | y        |            |      |
| 6   | 作成日時         | created_at     | Date     |     |     |                              | y        |            |      |
| 7   | 更新日時         | updated_at     | Date     |     |     |                              | y        |            |      |

### paper_stocks
- あとで確認する論文を保存

| No  | 論理名             | 物理名          | データ型 | PK  | UK  | FK              | Not Null | デフォルト | 備考 |
| --- | ------------------ | --------------- | -------- | --- | --- | --------------- | -------- | ---------- | ---- |
| 1   | ストックID         | paper_stocks_id | Integer  | y   |     |                 |          |            |      |
| 2   | チェック済みフラグ | is_checked      | Bool     |     |     |                 | y        | False      |      |
| 3   | 論文ID             | paper_id        | Integer  |     |     | papers.paper_id | y        |            |      |
| 4   | 作成日時           | created_at      | Date     |     |     |                 | y        |            |      |


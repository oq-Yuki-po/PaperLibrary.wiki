
# テーブル設計

## テーブル詳細

### arxiv_queries
- 論文の検索キーワードを保存

| No  | Name           | Type       | PK  | UK  | FK  | Not Null | Default | Memo                           |
| --- | -------------- | ---------- | --- | --- | --- | -------- | ------- | ------------------------------ |
| 1   | arxiv_query_id | Integer    | y   |     |     |          |         |                                |
| 2   | arxiv_query    | VCHAR(255) |     | y   |     | y        |         |                                |
| 3   | is_active      | Bool       |     |     |     | y        | True    | 検索時に使用するかどうかを判定 |
| 4   | created_at     | TimeStamp  |     |     |     | y        |         |                                |
| 5   | updated_at     | TimeStamp  |     |     |     | y        |         |                                |

### papers
- 論文の概要とPDFリンクを保存

| No  | Name           | Type      | PK  | UK  | FK                           | Not Null | Default | Memo |
| --- | -------------- | --------- | --- | --- | ---------------------------- | -------- | ------- | ---- |
| 1   | paper_id       | Integer   | y   |     |                              |          |         |      |
| 2   | title          | Text      |     |     |                              | y        |         |      |
| 3   | abstract       | Text      |     | y   |                              | y        |         |      |
| 4   | abstract_jp    | Text      |     | y   |                              |          |         |      |
| 5   | pdf_link       | Text      |     |     |                              | y        |         |      |
| 6   | arxiv_query_id | Integer   |     |     | arxiv_queries.arxiv_query_id | y        |         |      |
| 7   | created_at     | TimeStamp |     |     |                              | y        |         |      |
| 8   | updated_at     | TimeStamp |     |     |                              | y        |         |      |

### paper_stocks
- あとで確認する論文を保存

| No  | Name            | Type      | PK  | UK  | FK              | Not Null | Default | Memo |
| --- | --------------- | --------- | --- | --- | --------------- | -------- | ------- | ---- |
| 1   | paper_stocks_id | Integer   | y   |     |                 |          |         |      |
| 2   | is_checked      | Bool      |     |     |                 | y        | False   |      |
| 3   | paper_id        | Integer   |     |     | papers.paper_id | y        |         |      |
| 4   | created_at      | TimeStamp |     |     |                 | y        |         |      |
| 8   | updated_at      | TimeStamp |     |     |                 | y        |         |      |
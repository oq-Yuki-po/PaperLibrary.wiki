# API詳細設計

リクエストとレスポンスに関してはswaggerを参照すること

## /arxiv_query

### GET

- `arxiv_queries`テーブルから全レーコードを取得

### PUT

- `arxiv_queries`テーブルの`is_active`列をリクエストされた`arxiv_query_id`を条件に更新

### POST

- リクエストされた`arxiv_query`を`arxiv_queries`テーブルに登録
    - 重複チェック（→エラーの場合は409エラー）

### DELETE

- `arxiv_queries`テーブルからリクエストされた`arxiv_query_id`を条件にレコードを削除
    - CASCADE DELETE を設定してるので存在する場合は子レコードまで削除する

備考：登録ミスなどを時に使うAPI

## /paper_stock

### POST

- リクエストで受け取る`paper_id`を`paper_stocks`テーブルに登録

### PUT

- `paper_stocks`テーブルの`is_checked`列をリクエストされた`paper_id`を条件に更新

### DELETE

- `paper_stocks`テーブルからリクエストされた`paper_id`を条件にレコードを削除

## /papers

### GET

__リクエストパラメータによってWHERE句が異なるので注意__

- 以下のSQLにリクエストパラメータによってWhere句を追加していく
```SQL
SELECT arxiv_queries.arxiv_query_id,
    arxiv_queries.arxiv_query,
    papers.paper_id,
    papers.title,
    papers.abstract,
    to_char(papers.created_at, 'yyyy/mm/dd') as created_at,
    CASE
        WHEN paper_stocks.is_checked IS NULL THEN False
        ELSE True
    END as is_stocked,
    CASE
        WHEN paper_stocks.is_checked IS NULL THEN False
        ELSE paper_stocks.is_checked
    END
FROM test.arxiv_queries
    LEFT JOIN test.papers ON arxiv_queries.arxiv_query_id = papers.arxiv_query_id
    LEFT JOIN test.paper_stocks ON papers.paper_id = paper_stocks.paper_id
ORDER BY papers.created_at,
    arxiv_queries.arxiv_query_id,
    papers.paper_id
LIMIT 10
OFFSET {リクエストのpage * 10}
```
#### 指定された各パラメータ

- `created_at`

`DATE(papers.created_at) between '{指定されているcreated_atの値}(YYYY-MM-DD)' and '{指定されているcreated_atの値 + 1日}'`

- `arxiv_query_id`

`arxiv_queries.arxiv_query_id = {指定されているarxiv_query_idの値}`

- `is_stocked`
    - Trueの時
        `paper_stocks.is_checked IS NOT NULL`
    - Falseの時
        `paper_stocks.is_checked IS NULL`

- `is_checked`
    is_stockedがTrueの時のみ有効
    `AND paper_stocks.is_checked = {指定されているis_checkedの値}`
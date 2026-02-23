```mermaid
stateDiagram-v2
    [*] --> データの一覧表示GETメゾット(/)
    データの一覧表示GETメゾット(/) --> データの詳細表示GETメゾット(/number)
    データの詳細表示GETメゾット(/number) --> データの一覧表示GETメゾット(/)
    データの詳細表示GETメゾット(/number) --> データの編集GETメゾット(/edit/number)
    データの詳細表示GETメゾット(/number) --> データの削除確認ページGETメゾット(/delete/number)
    データの一覧表示GETメゾット(/) --> データの追加GETメゾット(/create)
    データの追加GETメゾット(/create)　--> データの追加htmlファイル(/public/aircraft_new.html): redirect
    データの追加htmlファイル(/public/aircraft_new.html) --> データの一覧表示GETメゾット(/)
    データの編集GETメゾット(/edit/number) --> データの更新POSTメゾット(/update/number)
    データの編集GETメゾット(/edit/number) --> データの詳細表示GETメゾット(/number)
    データの削除確認ページGETメゾット(/delete/number) --> データの削除POSTメゾット(/delete/number)
    データの削除POSTメゾット(/delete/number) --> データの一覧表示GETメゾット(/): redirect
    データの削除確認ページGETメゾット(/delete/number) --> データの詳細表示GETメゾット(/number)
    データの追加htmlファイル(/public/aircraft_new.html) --> データの登録POSTメゾット(/)
    データの更新POSTメゾット(/update/number) --> データの一覧表示GETメゾット(/): render
    データの登録POSTメゾット(/) --> データの一覧表示GETメゾット(/): redirect
```
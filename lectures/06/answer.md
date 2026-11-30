# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：
  - fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
  - glossary_search_glossary({'query': 'MCP'})
- STEP 4 の [tool call]：
  - aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})
  - aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning in S3 buckets'})
- 気づき・疑問：MCP サーバーのツール名には設定のサーバー名が付く。fetch はコマンドで起動し、AWS は URL に接続する。fetch のツール説明には本題と関係のないモデル向け指示文も含まれていたため、説明文もモデルへの入力として提供元と内容を確認する必要があると分かった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展
- やったこと：演習のエージェント（`app/mcp_agent.py`、モデルは Gemini API の gemini-3.5-flash-lite）に Sentry MCP を追加、次の 2 つを試した。
  1. わざとエラーを起こして Sentry に送り、エージェントに調べさせる
  2. 用語集で MCP を確認させたうえで、Sentry MCP の `--skills` が講座のどの考え方にあたるかを説明させる

  Sentry MCP は、Sentry CLI を入れて `sentry auth login` でログインし、`app/mcp_servers.json` に次の 1 行を書き足して、コマンドで起動した。

  ```json
  "sentry": {"command": "sentry", "args": ["mcp", "--skills", "inspect,docs"]}
  ```

  - 試した日付：2026-11-29、2026-11-30
  - 参照した公式ドキュメント：https://mcp.sentry.dev/ 、`sentry mcp --help` と `sentry event send --help`（Sentry CLI 0.51.0）
- 結果：

  **1. エラーを作って Sentry で調べる**

  演習のトラブル対応の表にある「最後のサーバーのあとに余分な `,` がある」設定ファイルを作り、Python で読み込んでエラーを起こした。エラーの出力をログファイルに保存し、Sentry CLI でそのまま送った。

  ```bash
  python3 -c "import json; json.load(open('mcp_servers_broken.json'))" 2> error.log
  sentry event send lau-dendoung/javascript-nextjs -m "$(tail -1 error.log)" -l error -E test --logfile error.log
  ```

  `--logfile` を付けると、ログの最後の 100 行が breadcrumbs（エラーの直前の記録）として付く。Sentry には issue `JAVASCRIPT-NEXTJS-3X`（`json.decoder.JSONDecodeError: Expecting property name enclosed in double quotes: line 4 column 3`）ができた。

  質問「いちばん新しい未解決の issue を 1 件選び、エラーの内容と直前のログ（breadcrumbs）を調べて、何が起きたか、原因の候補と直し方を短く教えて」の [tool call]：

  - sentry_find_organizations({'query': 'lau-dendoung'})
  - sentry_search_issues({'organizationSlug': 'lau-dendoung', 'query': 'is:unresolved', 'sort': 'new', 'projectSlugOrId': 'javascript-nextjs'})
  - sentry_get_sentry_resource({'resourceType': 'issue', 'resourceId': 'JAVASCRIPT-NEXTJS-3X', 'organizationSlug': 'lau-dendoung'})
  - sentry_get_issue_breadcrumbs({'issueId': 'JAVASCRIPT-NEXTJS-3X', 'organizationSlug': 'lau-dendoung'})
  - glossary_search_glossary({'query': 'Sentry'})（用語集にはなかった）
  - [usage] 入力 150,512 tokens / 出力 532 tokens / モデル応答 6 回

  回答は、`json.load()` が JSON の書き方の誤りで失敗したこと、ログのトレースバックで `json/decoder.py` から例外が出ていることを示した。原因の候補として「末尾に不要なカンマ」「シングルクォーテーション」「キーがダブルクォーテーションで囲まれていない」を挙げ、実際の原因（余分な `,`）も含まれていた。ただし、どのファイルかまでは特定できなかった。

  **2. 用語集で MCP を確認し、`--skills` を説明させる**

  まず `--list-tools`（API キー不要）で、`--skills` を付けないときと付けたときのツールの数を比べた。付けないと Sentry のツールは 76 個で、`sentry_delete_alert_rule` や `sentry_update_issue` など、データを変更・削除するツールも入っていた。`--skills inspect,docs` を付けると、検索・参照中心の 52 個に減った。この結果を質問に書いて聞いた。

  質問「Sentry MCP（sentry mcp）は --skills を付けないとツールが 76 個で削除・更新のツールも含まれ、--skills inspect,docs を付けると検索・参照中心の 52 個に減った。用語集で MCP とガードレールを確認し、--skills が講座のどの考え方にあたるか説明して」の [tool call]：

  - glossary_search_glossary({'query': 'MCP'})
  - glossary_search_glossary({'query': 'ガードレール'})
  - [usage] 入力 45,577 tokens / 出力 410 tokens / モデル応答 2 回

  回答は、`--skills` でツールを絞ることは、用語集の「ガードレール」（第3回）に書かれた「ツールの権限を絞る」にあたると説明した。理由として、削除や更新のツールを最初から渡さなければ意図しない変更を防げること、選ぶツールが減ると目的に合った動きになりやすいことを挙げた。

- 気づき・疑問：1 では、エージェントが issue の検索 → 内容 → 直前のログの順にツールを選び、ログのトレースバックから原因の候補を挙げられた。一方で、`python3 -c` で実行したためログにファイル名が残らず、どのファイルの誤りかまでは分からなかった。エージェントが調べられるのは Sentry に送った情報だけなので、エラーを送るときに何を含めるかが大切だと分かった。また、質問があいまいだと用語集の検索まで含めてモデル応答が 6 回になり、入力が 15 万トークンを超えた。

  2 では、ツールの数の違いを書かずに「--skills はどの考え方にあたるか」とだけ聞くと、モデルは Sentry のツールを呼ばずに「手順やプロンプトのセット」と推測して答え、正しくなかった。`--skills` で外されたツールはモデルには見えないので、モデルは何が絞られたのかを自分では確かめられない。`--list-tools` で人が確かめた事実を渡すと、用語集の「ガードレール」と正しく引用された。モデルの答えをそのまま信じず、[tool call] で根拠を確かめることが大切だと考えた。

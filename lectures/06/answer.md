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
- やったこと：演習のエージェント（`app/mcp_agent.py`、モデルは Gemini API の gemini-3.5-flash-lite）に、アプリのエラーや例外の調査に使える Sentry MCP をつないで使った。Sentry の公式ドキュメントで MCP サーバーの設定方法を調べ、演習の `app/mcp_servers.json` での書き方と比べた。
  - 調べた日付：2026-11-29
  - 参照した公式ドキュメント：
    - https://mcp.sentry.dev/
    - `sentry mcp --help`（Sentry CLI 0.51.0）
- 結果：

  | 調べること | Sentry MCP の公式ドキュメント | 演習の `app/mcp_servers.json` |
  |---|---|---|
  | 設定を書く場所 | 使うソフトウェアの `mcpServers` 形式の設定に書く | `app/mcp_servers.json` の `mcpServers` に 1 行書き足した |
  | コマンドで起動する書き方 | Sentry CLI を入れて `sentry auth login` でログインし、`{"command": "sentry", "args": ["mcp"]}` で起動する。|
  | URL で接続する書き方 | `"url": "https://mcp.sentry.dev/mcp"`。接続はすべて OAuth で、初回にブラウザで Sentry にログインする | `"url"` だけで接続し OAuth に対応していないため、使えなかった |
  | 有効になる範囲 | `sentry mcp <組織>/` や `<組織>/<プロジェクト>` で、使う組織・プロジェクトを絞れる。`--skills` で使うツールの種類を絞れる | このリポジトリのエージェントを動かしたときだけ |

  書き足した設定：

  ```json
  "sentry": {"command": "sentry", "args": ["mcp"]}
  ```

  質問「Sentry で自分の組織とプロジェクトを一覧して」の [tool call]：

  - sentry_whoami({})
  - sentry_find_organizations({})
  - sentry_find_projects({'regionUrl': 'https://de.sentry.io', 'organizationSlug': 'lau-dendoung'})
  - [usage] 入力 142,124 tokens / 出力 197 tokens / モデル応答 4 回

  回答には、組織 `lau-dendoung` とプロジェクト `javascript-nextjs` が表示された。

  `--list-tools` で見ると、Sentry のツールは 76 個あり、`sentry_delete_alert_rule` や `sentry_update_issue` など、データを変更・削除するツールも入っていた。そこで `"args": ["mcp", "--skills", "inspect,docs"]` に変えると、検索・参照中心の 52 個に減った。この設定で同じ内容を聞くと、入力は 67,627 tokens（モデル応答 3 回）だった。

- 気づき・疑問：設定は `mcpServers` の下にサーバー名と `command`/`args` を書く形で、演習の fetch と同じように 1 行足すだけで Sentry のツールが使えるようになった。モデルは `sentry_whoami` で自分を確認し、`sentry_find_organizations` の結果の `regionUrl` を `sentry_find_projects` に渡していて、ツールの結果を見て次の引数を決めていた。一方で、ツールが 76 個あると、短い質問でも入力が 14 万トークンを超えた。ツールの説明文がすべてモデルに渡るためで、`--skills` で使う範囲を絞ることは、トークンを減らすことと、誤って削除ツールを呼ばせないことの両方に役立つと考えた。

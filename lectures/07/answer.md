# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
  # aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`EKL2BOFETOJ07`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text

```

- 気づき・疑問：`allowed_emails` を `@example.com`など架空のメールアドレスにすると plan がエラーになり、有効なメールアドレスに直す必要があった。保存した plan を apply するには、先に `terraform plan` がエラーなく完了している必要があると分かった。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展2
- やったこと：Lambda のバージョンと `live` エイリアスを設定し、Nova Micro の10%カナリア、全体切り替え、v1 への切り戻しを実施した。続けて AI に `maxTokens=16` の Green を扱わせ、回答が途中で切れることをログで確認して切り戻した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
- AI ツールを使った箇所と、自分で確かめた範囲：Copilot に Terraform 構成・plan の確認や Blue/Green の実行を補助させた。各 apply 前に plan を確認して承認し、カナリアのバージョン別実行回数、CloudWatch Logs のモデル・`stopReason`・実行時間を確認した。Green の回答が途中で切れることを確認して、切り替えずに切り戻す判断をした。
- 気づき・疑問：今回はコマンドの実行をAIに任せたため、Planの内容と実行ログを照合し、AIの提案が適切かどうかを自分でも確認したうえで承認することが大切だと分かった。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：エラー0件、回答が質問に沿う、コールドスタートを除く応答時間がBlueの2倍以内。30回でGreenが3件未満なら追加呼び出しを行う。
- 2-1 Green の変更：`model_id` を Nova Lite から Nova Micro に変更した。
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：エイリアス化 `Plan: 3 to add, 3 to change, 2 to destroy.`。カナリア `Plan: 0 to add, 2 to change, 0 to destroy.`。切り替え `Plan: 0 to add, 1 to change, 0 to destroy.`。切り戻し `Plan: 0 to add, 1 to change, 0 to destroy.`
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：30回中、v1（Nova Lite）が26回、v2（Nova Micro）が4回。エラーは0件で、両方とも `stopReason` は `end_turn`。Green の回答はすべて挨拶として自然だった。コールドスタートを除く中央値は v1 が約535 ms、v2 が約351 ms（初回はそれぞれ約2869 ms、約2448 ms）。
- 2-1 切り替えたか、切り戻したか、その理由：基準を満たしたため v2 に全体切り替えし、30回すべて v2 で実行されたことを確認した。その後、教材の手順どおり v1 に切り戻した。
- 2-1 切り戻しにかかった時間：約12.7秒（Terraform apply の実行時間）。
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：AWS CLI で alias を v2 に変更した後、plan に `function_version = "2" -> "1"` が出た。Terraform の設定（v1）にそろえ、承認後に apply した。
- 2-2 使った AI と、指示（貼り付け）：VS Code の Copilot agent。指示：「simplechat の Lambda を live alias の重み付けで Blue/Green に切り替える。Green は `maxTokens=16`。基準はエラー0件、回答が途中で切れない（`stopReason` が `max_tokens` ではない）、コールドスタートを除く応答時間が Blue の2倍以内。30回で Green が3件未満なら追加呼び出しをする。各 apply 前に plan を報告して承認を待ち、カナリア後にバージョン別の回数・エラー・応答時間・回答の完全性を報告して切り替えか切り戻しか提案し、最後の apply 前にも承認を待つ。承認された plan ファイルだけを適用し、`-auto-approve`、`terraform destroy`、Terraform state の操作、AWS の直接変更はしない。アカウント ID・メールアドレス・トークンは報告しない。」
- 2-2 ① デプロイの報告と、自分の判断：AI は実行先の guard、`Plan: 0 to add, 2 to change, 0 to destroy`、削除・置き換えなしを報告した。plan を確認して承認し、apply は `0 added, 2 changed, 0 destroyed` で完了。新バージョンは v3。
- 2-2 ② カナリアの状況の報告と、自分の判断：AI の報告：60回中 v1 が54回、v3 が6回。エラー0件。v1 は Nova Lite・`end_turn`、v3 は Nova Micro・全6件が `stopReason=max_tokens` で、各出力16トークンの途中で切れていた。コールドスタートを除く中央値は v1 約553 ms、v3 約343 ms。速度・エラー基準は満たすが、回答の完全性の基準を満たさないため、AI は切り戻しを提案。人も v1 への切り戻しを選択した。
- 2-2 ③ 切り替えの報告と、自分の判断：AI は `Plan: 0 to add, 1 to change, 0 to destroy`（routing_config を削除して v1 に戻す）を報告。基準未達のため、報告を確認して切り戻しを承認した。apply は `0 added, 1 changed, 0 destroyed` で完了し、追加の30回もすべて v1 で実行された。
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：2-2 では承認前に apply せず、承認された plan だけを適用し、`-auto-approve` は使わなかった。AI は `maxTokens=16` の Green をカナリアで検出し、回答が途中で切れるため切り戻しを提案した。2-1 は自分でモデルを変えて切り替え・切り戻しを行い、2-2 はAIの報告を確認して判断した。

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：後で行う（予定の時期：2026年12月末）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：

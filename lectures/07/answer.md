# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
Plan: 36 to add, 0 to change, 0 to destroy.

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

- STEP 4 の apply の最後の行：
Apply complete! Resources: 36 added, 0 changed, 0 destroyed.

- STEP 4 の `cloudfront_distribution_id`："E27BZRZTB2J4VL"

- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 

- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-05T19:24:10.505000+00:00 2026/12/05/[$LATEST]6e2ed809f6354d7495376da9e7247112 Using model: us.amazon.nova-lite-v1:0
2026-12-05T19:24:11.799000+00:00 2026/12/05/[$LATEST]6e2ed809f6354d7495376da9e7247112 Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、私は現在のリアルタイムのデータにアクセスすることはできません。ビエンチャン（ラオスの首都）の明日の天気予報を確認するには、天気予報ウェブサイトやアプリ（例：Weather.com、Yahoo Weather、Google Weatherなど）を利用することをおすすめします。これらのプラットフォームは最新の天気情報を提供し、詳細な予報を閲覧できます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 10, "outputTokens": 87, "totalTokens": 97, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T19:24:11.806000+00:00 2026/12/05/[$LATEST]6e2ed809f6354d7495376da9e7247112 REPORT RequestId: f254ae00-63de-4fec-83b1-8b580eedaedbDuration: 3184.38 ms     Billed Duration: 3547 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 362.31 ms
2026-12-05T19:24:24.417000+00:00 2026/12/05/[$LATEST]6e2ed809f6354d7495376da9e7247112 Using model: us.amazon.nova-lite-v1:0
2026-12-05T19:24:25.403000+00:00 2026/12/05/[$LATEST]6e2ed809f6354d7495376da9e7247112 Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、リアルタイムのデータにアクセスすることはできません。現在時刻を確認するには、お使いのデバイスの時計をご確認いただくか、インターネットを通じてリアルタイムの時刻情報を提供するウェブサイトをご利用ください。例えば、Google で「現在の時刻」と検索すると、現在の時刻が表示されます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 105, "outputTokens": 74, "totalTokens": 179, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T19:24:25.405000+00:00 2026/12/05/[$LATEST]6e2ed809f6354d7495376da9e7247112 REPORT RequestId: 467d1e72-4269-43be-b139-5f0c111344c1Duration: 988.77 ms      Billed Duration: 989 ms Memory Size: 128 MB     Max Memory Used: 90 MB
2026-12-05T19:24:42.758000+00:00 2026/12/05/[$LATEST]6e2ed809f6354d7495376da9e7247112 Using model: us.amazon.nova-lite-v1:0
2026-12-05T19:24:44.864000+00:00 2026/12/05/[$LATEST]6e2ed809f6354d7495376da9e7247112 Bedrock response: {"output": {"message": {"content": [{"text": "私は多岐にわたるトピックに関する幅広い情報を提供することができます。以下に主なカテゴリーと例を示します：\n\n1. **一般的な知識**:\n   - 歴史的事実（例：第二次世界大戦の年表）\n   - 科学的概念（例：相対性理論の基本）\n   - 地理的情報（例：世界の国々と首都）\n\n2. **技術とコンピューター**:\n   - プログラミング言語（例：Pythonの基本的な構文）\n   - テクノロジーの動向（例：最新のスマートフォンの機能）\n   - ハードウェア情報（例：CPUとGPUの違い）\n\n3. **文化とエンターテイメント**:\n   - 映画やテレビ番組の情報（例：最新の映画の予告編やレビュー）\n   - 音楽やアーティストの情報（例：有名なミュージシャンのディスコグラフィー）\n   - 本や作家に関する情報（例：有名な小説のあらすじ）\n\n4. **健康とウェルネス**:\n   - 一般的な健康情報（例：健康的な食事の基本）\n   - 運動やフィットネスのアドバイス（例：筋力トレーニングの基本）\n   - メンタルヘルスのヒント（例：ストレス管理の方法）\n\n5. **教育と学習**:\n   - 数学の問題解決（例：微積分の基本）\n   - 言語学習のヒント（例：英語の基本的な文法）\n   - 勉強法のアドバイス（例：効果的なメモの取り方）\n\n6. **ニュースと時事問題**:\n   - 最新のニュース（注意：リアルタイムのデータは提供できません）\n   - 世界的なイベントの概要（例：オリンピックのハイライト）\n   - 経済や政治の動向に関する情報（例：主要な経済指標の説明）\n\n上記はあくまで一部の例であり、様々なトピックに関する質問にお答えすることができます。具体的な質問があれば、いつでも私に尋ねてください。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 192, "outputTokens": 472, "totalTokens": 664, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T19:24:44.885000+00:00 2026/12/05/[$LATEST]6e2ed809f6354d7495376da9e7247112 REPORT RequestId: c7e57e38-39b7-41a5-9644-e8f83c6215d1Duration: 2127.85 ms     Billed Duration: 2128 ms        Memory Size: 128 MB     Max Memory Used: 90 MB
```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展1まで

- やったこと：lec07 ブランチで AWS SSO ログイン・Bedrock 呼び出し確認・state 用 S3 バケット作成・フロントエンドビルド・terraform.tfvars 設定・plan / apply（36 リソース作成）・ブラウザログインとチャット送信・未認証 curl（401）確認・CloudWatch Logs 取得まで実施。

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
動作：2026-12-05T19:24:10Z〜19:24:44Z（UTC）に us.amazon.nova-lite-v1:0 で 3 回応答を確認（共有ロールへの切替なし）。トークン数は 1 回目 inputTokens: 10, outputTokens: 87（計 97）、2 回目 inputTokens: 105, outputTokens: 74（計 179）、3 回目 inputTokens: 192, outputTokens: 472（計 664）と履歴蓄積に伴い増加。実行時間は初回コールドスタート（Init Duration: 362.31 ms）込みで 3184.38 ms（課金 3547 ms）、2 回目 988.77 ms、3 回目 2127.85 ms。メモリは 128 MB 設定で最大 90 MB 使用。

公開範囲：CloudFront URL は非公開運用。Cognito は管理者作成のみ（allow_admin_create_user_only = true）で画面からサインアップ不可、allowed_emails 登録ユーザーのみログイン可能。API Gateway（/prod/chat）は Cognito オーソライザで保護され、未認証リクエストは HTTP/2 401（UnauthorizedException）で拒否。

構成：CloudFront（aws_cloudfront_distribution.website、aws_cloudfront_origin_access_control.website）、S3 配信（aws_s3_bucket.website、aws_s3_object.*、バケットポリシー等）、Cognito（aws_cognito_user_pool.chatbot、aws_cognito_user_pool_client.chatbot、aws_cognito_user.allowed[0]）、API Gateway（aws_api_gateway_rest_api.chatbot、aws_api_gateway_resource.chat、aws_api_gateway_method.chat_post、aws_api_gateway_authorizer.cognito、aws_api_gateway_integration.chat_post、aws_api_gateway_deployment.chatbot、aws_api_gateway_stage.prod）、Lambda・IAM・ログ（aws_lambda_function.chat、aws_iam_role.chat_lambda、aws_iam_role_policy.chat_lambda_bedrock、aws_iam_role_policy_attachment.chat_lambda_basic、aws_lambda_permission.api_gateway、aws_cloudwatch_log_group.chat_lambda）。state 管理用に simplechat-tfstate-<ACCOUNT_ID>-us-east-1 バケットを使用。

月額試算：
- 前提：
    - 利用規模（仮定）：利用者 100 人 × 1 日 10 回 × 月 20 日 ＝ 20,000 回/月
    - 1 回あたりの平均トークン数（STEP 5 ログの 3 回平均）：入力 約 102.3 トークン、出力 211 トークン（合計：月間入力 約 205万トークン、月間出力 422万トークン）
    - モデル・リージョン：`us.amazon.nova-lite-v1:0`（`us-east-1`、オンデマンド）
    - 単価（Amazon Bedrock 料金ページで確認）：入力 $<確認した単価> / 100万トークン、出力 $<確認した単価> / 100万トークン
  - 推論の月額計算：
    - `2.046 × $<入力単価> ＋ 4.22 × $<出力単価> ＝ 約 $<計算結果> / 月`
  - その他の AWS サービス（無料利用枠控除前の従量課金対象）：
    - Lambda（20,000 リクエスト、128 MB × 平均約 2.1 秒）、API Gateway（REST API 20,000 リクエスト）、CloudFront・S3（静的ファイル配信）、CloudWatch Logs（ログ取り込み・7日保持）にも利用量に応じた従量課金が発生する（別途 AWS 料金表・無料枠条件を確認）。

- AI ツールを使った箇所と、自分で確かめた範囲：コマンドの実行、AWS 出力・ログ・ブラウザ動作・401 応答の確認は自分で行い、answer.md の構成整理や文章作成の補助に AI を使用。

- 気づき・疑問：最初は手順に沿って進めただけだったが、個々のサービスを画面から手作業で作らなくても、設定ファイルと Terraform だけで認証付きの Web アプリと LLM 連携が一通り稼働することに面白さを感じた。一方で、ログを見ると会話履歴の蓄積に伴って入力トークン数が増え、初回起動時にはコールドスタート時間もかかるため、実際の運用ではコストや応答速度を意識した設計・片付けが重要になると気づいた。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
`simplechat/terraform/terraform.tfvars` の `model_id` を `"us.amazon.nova-lite-v1:0"` から `"us.amazon.nova-micro-v1:0"` に変更。モデルを切り替えたときに、インフラ全体を作り直さず Lambda の環境変数のみが更新されることと、応答速度や回答の違いを確かめるため。

- plan の差分（最後の行と、変わるリソース）：
`Plan: 0 to add, 1 to change, 0 to destroy.`
`aws_lambda_function.chat` が `update in-place` となり、`environment.variables.MODEL_ID` が `"us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"` に変更。

- 変更の前後の結果（同じ質問での違い）：
モデルが `us.amazon.nova-lite-v1:0` から `us.amazon.nova-micro-v1:0` に切り替わったことをログで確認。今回のログでは会話履歴の蓄積により入力トークンが `677` → `1202` に増加し、出力トークンは `512`（`stopReason: "max_tokens"`）で上限に達した。実行時間（`Duration`）は初回コールドスタート込みで `4586.67 ms`、2回目は `2417.86 ms` だった。

- 戻し方と、戻した結果：
`terraform.tfvars` の `model_id` を `"us.amazon.nova-micro-v1:0"` から元の `"us.amazon.nova-lite-v1:0"` に書き戻して保存し、`terraform plan -out=day7.tfplan` と `terraform apply day7.tfplan` を実行。
`aws_lambda_function.chat` の環境変数 `MODEL_ID` が `"us.amazon.nova-micro-v1:0" -> "us.amazon.nova-lite-v1:0"` に更新（7秒で完了）され、`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.` と `model_id = "us.amazon.nova-lite-v1:0"` を確認した。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
Google Gemini API（`https://generativelanguage.googleapis.com/v1beta/models/{model}:generateContent`）、使用モデルは `gemini-3.5-flash-lite`（最初は `gemini-2.5-flash` を指定）

- API の仕様（認証・リクエストとレスポンスの形）：
`x-goog-api-key` ヘッダーと `Content-Type: application/json` で認証し、`contents`（各要素に `role` と `parts: [{"text": ...}]`）および `generationConfig` を POST 送信する。レスポンス JSON の `candidates[0].content.parts[0].text` から応答テキストを取得し、履歴の `assistant` は `model` に変換する

- API キーの渡し方：Terraform 変数（`TF_VAR_gemini_api_key`）経由で `terraform apply` を行い、Lambda の環境変数 `GEMINI_API_KEY`（モデル名は `GEMINI_MODEL`）として渡した

- 観測した失敗と、その原因・修正の根拠：最初は AWS 認証情報の期限切れ・未設定で `terraform plan` / `aws sts get-caller-identity` が失敗し、AWS access portal から最新キーを再設定して解消。その後、Lambda 実行時に `gemini-2.5-flash` で HTTP 404（新規ユーザー向け提供終了で `models/gemini-3.5-flash-lite` への更新案内）が発生したため、`lambda/index.py` のデフォルトモデルを `gemini-3.5-flash-lite` に変更して再適用した
- 動作の結果（Lambda のログなど）：`Using Gemini model: gemini-3.5-flash-lite` で Lambda が正常動作し、チャット画面から単発応答および会話履歴を引き継いだ複数ターンの応答を確認した

- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：（発展1 で終了のため実施せず）

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。

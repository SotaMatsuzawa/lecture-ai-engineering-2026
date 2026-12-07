# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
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
    + source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0="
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

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E2VY0SGQI6SL9Z
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401（本文は `{"message":"Unauthorized"}`）
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドに `?Switching` を加えて表示した行。アカウント ID は伏せた）：

```text
2026-12-07T03:04:12.776000+00:00 2026/12/07/[$LATEST]3aedff877ef64660a4dd18ce7f726107 Using model: us.amazon.nova-lite-v1:0
2026-12-07T03:04:15.649000+00:00 2026/12/07/[$LATEST]3aedff877ef64660a4dd18ce7f726107 Switching to the shared Bedrock role (temporary, for lecture 7): arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock
2026-12-07T03:04:17.233000+00:00 2026/12/07/[$LATEST]3aedff877ef64660a4dd18ce7f726107 Bedrock response: {"output": {"message": {"content": [{"text": "LoRA（Low-Rank Adaptation）は、大規模言語モデルの微調整を効率的に行うための技術です。パラメータの多くを変更せずに、低ランク近似を用いてモデルを微調整し、メモリと計算コストの削減を図ります。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 12, "outputTokens": 68, "totalTokens": 80, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T03:04:17.236000+00:00 2026/12/07/[$LATEST]3aedff877ef64660a4dd18ce7f726107 REPORT RequestId: 1558091d-f352-4da6-b845-338a9423fee5	Duration: 6298.15 ms	Billed Duration: 6646 ms	Memory Size: 128 MB	Max Memory Used: 92 MB	Init Duration: 346.98 ms
```

- 気づき・疑問：
  - 自分のアカウントの Bedrock は `ThrottlingException`（Too many tokens per day）で使えず、3秒ほどで共有の Bedrock に切り替わった。回答までの 6.3 秒のうち、約半分がこの切り替え待ちだった
  - plan では、Lambda に許可される操作が `bedrock:InvokeModel`・`bedrock:InvokeModelWithResponseStream`・`sts:AssumeRole` だけだと、適用する前に読めた。何が作られ、何が許されるかを、作る前に確かめられるのが Terraform の利点だと感じた

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：演習の STEP 1〜5 を、GitHub Codespaces ではなく手元の Mac（Terraform v1.17.3、AWS CLI 2.36.42）で行い、初回デプロイを完了した。画面にログインして質問を1回送り、ログ・公開範囲・構成を確かめ、月額を試算した
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - **動作**：2026-12-07 12:04（日本時間）に、画面から「LoRAとは何ですか？2文で教えてください。」を送った。モデルは `us.amazon.nova-lite-v1:0`。自分のアカウントの Bedrock は使えず、共有の Bedrock に切り替わった。トークン数は入力 12・出力 68。Lambda の実行時間は 6,298 ms（初回起動 347 ms は別）、メモリは 128 MB 中 92 MB を使った
  - **公開範囲**：
    - 画面の URL（CloudFront）は、URL を知っていれば誰でも開ける。ただし質問するにはログインが要る
    - API は、Cognito のトークンがないと 401 で拒否される（API Gateway の `COGNITO_USER_POOLS` の認可）。拒否は API Gateway で止まるので、Lambda は動かない
    - サインアップは誰もできない（Cognito の `allow_admin_create_user_only = true`）。ログインできるのは、`allowed_emails` に書いた自分のアドレスだけ
    - ログインしないと、質問の送信も回答の取得もできない
  - **構成**（`terraform state list` で確認）：

    | 役割 | リソース |
    |---|---|
    | 画面の配信（CDN） | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website` |
    | 画面ファイルの保存 | `aws_s3_bucket.website` と公開禁止・ポリシー・CORS の設定、`aws_s3_object`（`index.html`・`config.js`・画面ファイル2つ） |
    | 利用者の認証 | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed` |
    | API の入口 | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_authorizer.cognito`、`/chat` のリソース・メソッド・統合、`prod` のステージなど |
    | アプリの処理 | `aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`、`aws_iam_role.chat_lambda` |
    | 回答の生成（権限） | `aws_iam_role_policy.chat_lambda_bedrock`（Bedrock の呼び出しと共有ロールの引き受け） |
    | ログ | `aws_cloudwatch_log_group.chat_lambda` |

  - **月額試算**（推論のみ）：
    - 前提：利用者 100 人 × 1 日 10 回 × 20 日 = 月 20,000 回。1 回あたり入力 12・出力 68 トークン（上のログの1回分。会話を続けない場合）
    - 単価：Amazon Nova Lite、us-east-1、オンデマンドで、入力 $0.00006／1K トークン、出力 $0.00024／1K トークン（AWS の公開料金データ `AmazonBedrock/current/us-east-1/index.json`、公開日 2026-12-04 で確認。料金ページは表が画面描画時に読み込まれる形式で、ツールでは数字を取れなかった）
    - 計算：20,000 ×（12 × 0.00006 ＋ 68 × 0.00024）÷ 1,000 = **月 $0.34**
    - 注意：
      - モデル ID は `us.` で始まるクロスリージョン推論のもの。上の単価は us-east-1 のオンデマンドの単価で、クロスリージョン推論でも同じかは確かめていない
      - 会話を続けると、それまでの会話も入力に入るので、入力トークンは回を追うごとに増える
      - Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の料金は含めていない
- AI ツールを使った箇所と、自分で確かめた範囲：Claude Code に、AWS へのログイン設定、Terraform の導入・plan・apply、ログの取得、料金データの確認、この欄の下書きを任せた。ブラウザでのログインの許可、画面へのログインと質問の送信は自分で行い、回答が返ることを画面で確かめた
- AI ツールを使った箇所と、自分で確かめた範囲：
- 気づき・疑問：
  - 推論の料金は月 $0.34 と小さい。CloudFront や API Gateway などの固定的な料金のほうが大きくなる可能性があり、推論だけで判断すると見誤りそう
  - 入力が 12 トークンしかなく、指示文（システムプロンプト）が付いていないことが分かった。指示文を足したり会話を続けたりすると、入力が増えて試算が変わる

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

- 片付けの状況：済（2026年12月7日）
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
- 削除後の確認：コンソールの代わりに AWS CLI で、us-east-1 の S3・CloudFront・Lambda・API Gateway・Cognito・CloudWatch Logs・IAM ロールに `simplechat` のリソースが残っていないこと（いずれも 0 件）を確かめた

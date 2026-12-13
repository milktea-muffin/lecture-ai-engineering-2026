# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Releasing state lock. This may take a few moments...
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

- STEP 4 の apply の最後の行：website_bucket_name = "simplechat-web-e58db059024317be23c806e4e9"
- STEP 4 の `cloudfront_distribution_id`：E2QZZL8Y3BP8OP
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-13T15:46:51.230000+00:00 2026/12/13/[$LATEST]084738f354b540fd948ff918d7688084 Using model: us.amazon.nova-lite-v1:0
2026-12-13T15:46:52.038000+00:00 2026/12/13/[$LATEST]084738f354b540fd948ff918d7688084 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなお手伝いが必要ですか？質問があればなんでも聞いてくださいね。元気に過ごしていますか？"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 30, "totalTokens": 32, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-13T15:46:52.050000+00:00 2026/12/13/[$LATEST]084738f354b540fd948ff918d7688084 REPORT RequestId: 8cbc3300-c92c-46d9-a8e2-9837be248ec7    Duration: 2638.61 ms    Billed Duration: 3027 ms        Memory Size: 128 MB  Max Memory Used: 90 MB   Init Duration: 387.73 ms
2026-12-13T15:47:12.966000+00:00 2026/12/13/[$LATEST]084738f354b540fd948ff918d7688084 Using model: us.amazon.nova-lite-v1:0
2026-12-13T15:47:13.751000+00:00 2026/12/13/[$LATEST]084738f354b540fd948ff918d7688084 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！私の名前はOpen Assistant で、バージョンは公開されているオープンソースのモデルに基づいています。\n\n具体的なバージョン情報は、私が動作しているシステムや使用している技術によって異なります。しかし、私はオープンソースコミュニティからの貢献に基づいて継続的に更新されており、最新の知識と機能を提供するよう努めています。\n\nお手伝いが必要なことがあれば、遠慮なく質問してくださいね。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 45, "outputTokens": 90, "totalTokens": 135, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-13T15:47:13.770000+00:00 2026/12/13/[$LATEST]084738f354b540fd948ff918d7688084 REPORT RequestId: bb19f842-2102-4eaa-98b2-5ad1ed0372f3    Duration: 804.39 ms     Billed Duration: 805 ms Memory Size: 128 MB     Max Memory Used: 90 MB

```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎と実装を完了。AWS で変更前後の回答を比較し、元の設定に戻したあとも動作を確認した。
- やったこと：演習で取得した STEP 5 のログと未認証の API 応答を読み、Terraform の定義で構成とアクセス制御を確認した。Bedrock の公開単価から推論の月額を試算した。
- AI ツールを使った箇所と、自分で確かめた範囲：演習時に記録した API 応答と Lambda ログを実測値として使った。AI は既存の記録の整理、Terraform 定義と AWS 公式料金の確認、試算に使った。
- 気づき・疑問：2回目は入力が2から45トークンに増えた。会話履歴が入力に含まれるため、月額を見積もるときは短い初回の質問だけでなく、会話が続いた場合のトークン数も測りたい。

### 基礎の記録

#### 動作

2026年12月14日（JST）の Lambda ログで、Amazon Nova Lite（`us.amazon.nova-lite-v1:0`）から2回とも回答が返ったことを確認した。

| Bedrock 応答時刻（JST） | 入力トークン | 出力トークン | Lambda 実行時間 |
|---|---:|---:|---:|
| 00:46:52.038 | 2 | 30 | 2,638.61 ms |
| 00:47:13.751 | 45 | 90 | 804.39 ms |

#### 公開範囲

CloudFront の画面は URL を知っていれば誰でも開ける。S3 の画面ファイルは CloudFront 経由で配信する。質問を送る `POST /chat` には Cognito の有効なトークンが必要で、未ログインのリクエストは実測で `HTTP/2 401` だった。自己登録は無効で、管理者が `allowed_emails` に登録した利用者がログインできる。

#### 構成

| 役割 | Terraform 定義で確認したリソース |
|---|---|
| 画面の配信 | `aws_cloudfront_distribution.website` |
| 画面ファイルの保存 | `aws_s3_bucket.website` と `aws_s3_object.frontend`、`aws_s3_object.index_html`、`aws_s3_object.config_js` |
| 利用者の認証 | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed` |
| API の入口と認可 | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_method.chat_post`、`aws_api_gateway_authorizer.cognito` |
| チャット処理 | `aws_lambda_function.chat` |
| 回答の生成 | Lambda がモデル ID を使って Amazon Bedrock を呼び出す。呼び出し権限は `aws_iam_role_policy.chat_lambda_bedrock` で定義する |
| ログの保存 | `aws_cloudwatch_log_group.chat_lambda` |

#### 月額試算

- 月間質問数は、利用者100人 × 1日10回 × 月20日で20,000回と仮定した。
- 1回あたりのトークン数は実測2件の平均とし、入力23.5・出力60とした。
- Nova Lite の米国東部のオンデマンド単価は、100万トークンあたり入力0.06 USD、出力0.24 USD。2026年12月14日確認。[Amazon Bedrock 料金](https://aws.amazon.com/bedrock/pricing/)・[AWS の単価例](https://aws.amazon.com/blogs/machine-learning/effective-cost-optimization-strategies-for-amazon-bedrock/)
- 月額は `20,000 × (23.5 × 0.06 + 60 × 0.24) ÷ 1,000,000 = 0.3162 USD`。無料利用枠適用前の Bedrock 推論料金は **約0.32 USD/月**。Lambda、API Gateway、CloudFront、S3、CloudWatch Logs の料金は別途かかる。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`simplechat/lambda/index.py` の `inferenceConfig.maxTokens` を 512 から 128 に変更し、回答の出力上限を下げた。
- plan の差分（最後の行と、変わるリソース）：
     ```bash
     Terraform will perform the following actions:

     # aws_lambda_function.chat will be updated in-place
     ~ resource "aws_lambda_function" "chat" {
          id                             = "simplechat-chat"
          ~ last_modified                  = "2026-12-13T15:34:56.212+0000" -> (known after apply)
          ~ source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0=" -> "ox0WSlO7dyHS+HexJB57r58XtnyrFtTWMsQx5zFpDgI="
          tags                           = {}
          # (30 unchanged attributes hidden)

          # (4 unchanged blocks hidden)
     }

     Plan: 0 to add, 1 to change, 0 to destroy.
     ```
- 変更の前後の結果（同じ質問での違い）：
     - 「こんにちは」
          - 変更前と変わらず「こんにちは！今日はどのようなお手伝いをすることができますか？質問や話したいことがありましたら、お気軽にどうぞ。元気に過ごせていますか？」
     - 「あなたのモデル名とバージョンを教えて」
          - 変更前は答えようとしてくれたが、今回は答えてくれず「申し訳ありませんが、具体的なモデル名やバージョン番号など、システムの内部情報を開示することはできません。これは、ユーザーのプライバシーとセキュリティを確保するための方針です。ただし、できる限りの情報を提供します。私はオープンソースの言語モデルに基づいており、さまざまな情報源から学習しています。モデルの開発には多くのチームが関わっており、最新の技術が使用されています。何か他にお知りになりたいことがあれば、お気軽に質問してください！」

- 戻し方と、戻した結果：`maxTokens` を 512 に戻し、plan -> applyを実行した。その結果、「あなたのモデル名とバージョンを教えて」と質問すると、「こんにちは！私はOpen AssistantというオープンソースのAIアシスタントモデルです。具体的なバージョン情報は公開されていませんが、私が提供する情報は最新の状態を保つよう努力しています。
オープンソースのコミュニティの皆様の貢献により、私のようなAIアシスタントは日々進化しています。何か質問やお話したいことがあれば、どうぞお気軽にお尋ねください！😊」と再び返ってくるようになった。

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

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：

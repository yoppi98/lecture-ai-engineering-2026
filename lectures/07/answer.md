# 第7回 解答

## 演習

- STEP 3 の plan の最後の行：

  `Plan: 36 to add, 0 to change, 0 to destroy.`

- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック：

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

  `Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`

- STEP 4 の `cloudfront_distribution_id`：

  `E36EJT2ENEUH8K`

- STEP 5 のログイン前の API の結果（curl の1行目）：

  `HTTP/2 401`

- STEP 5 の Lambda のログ：

```text
2026-12-07T06:00:12.926000+00:00 2026/12/07/[$LATEST]eac59c638ae44589ace2a42a9ada82d8 Using model: us.amazon.nova-lite-v1:0
2026-12-07T06:00:13.871000+00:00 2026/12/07/[$LATEST]eac59c638ae44589ace2a42a9ada82d8 Bedrock response: {"output": {"message": {"content": [{"text": "I'm doing well, thank you for asking! As an AI, I don't have feelings or emotions, but I'm here and ready to assist you with any questions or tasks you might have. How can I help you today? If you have any topics you're curious about or need information on, feel free to let me know!"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 3, "outputTokens": 73, "totalTokens": 76, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T06:00:13.887000+00:00 2026/12/07/[$LATEST]eac59c638ae44589ace2a42a9ada82d8 REPORT RequestId: df43fb57-23b0-4e61-ae87-813203f24411    Duration: 2697.19 ms      Billed Duration: 3037 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 339.70 ms
```

- 気づき・疑問：

  Terraformを用いることで、36個のAWSリソースを一括で作成できることを確認した。また、CloudFrontの作成には2分48秒かかり、リソースによって作成に必要な時間が異なることが分かった。認証なしのAPIアクセスが拒否されることも確認できた。

## 宿題

- どこまで進んだか：基礎

- やったこと：

  AWS上にAmazon Bedrockを利用したチャットアプリをデプロイし、動作確認を行った。Lambdaのログから使用したモデル、トークン数、実行時間を確認した。また、Terraformのplanとapplyの結果からAWSリソースの構成を整理し、月額推論費用を試算した。

- 基礎の記録（動作・公開範囲・構成・月額試算）：

  **動作**

  - 実行時刻：2026年12月7日 06:00:12 UTC
  - 使用モデル：`us.amazon.nova-lite-v1:0`
  - 入力トークン数：3
  - 出力トークン数：73
  - 合計トークン数：76
  - Lambda実行時間：2697.19 ms
  - 課金対象時間：3037 ms
  - 初期化時間：339.70 ms
  - メモリ設定：128 MB
  - 最大メモリ使用量：90 MB

  ログから、Bedrockを利用して正常に回答が生成されていることを確認した。

  **公開範囲**

  CloudFrontのURLを知っていれば誰でもログイン画面にアクセスできるが、チャット機能を利用するにはCognitoによる認証が必要である。

  認証情報なしでAPIに直接POSTリクエストを送信したところ、HTTP/2 401が返された。このため、認証されていない利用者はチャット機能を利用できない。また、Cognitoの設定で管理者のみがユーザーを作成できるため、一般利用者によるサインアップはできない。

  **構成**

  | 役割 | AWSサービス | Terraformリソース |
  |---|---|---|
  | 画面の配信 | Amazon CloudFront | `aws_cloudfront_distribution.website` |
  | 画面の保存 | Amazon S3 | `aws_s3_bucket.website` |
  | 利用者の認証 | Amazon Cognito | `aws_cognito_user_pool.chatbot` |
  | APIの入口 | Amazon API Gateway | `aws_api_gateway_rest_api.chatbot` |
  | アプリの処理 | AWS Lambda | `aws_lambda_function.chat` |
  | 回答の生成 | Amazon Bedrock | `aws_iam_role_policy.chat_lambda_bedrock`で呼び出し権限を設定 |
  | ログの保存 | Amazon CloudWatch Logs | `aws_cloudwatch_log_group.chat_lambda` |

  Lambdaの実行環境はPython 3.14、メモリは128 MB、タイムアウトは30秒である。また、CloudWatch Logsのログ保存期間は7日間に設定されている。

  **月額試算**

  利用者100人が1日10回、月20日利用すると仮定した。

  - 月間質問数：100 × 10 × 20 = 20,000回
  - 1回あたりの入力トークン数：3
  - 1回あたりの出力トークン数：73
  - 入力単価：0.00006ドル / 1,000トークン
  - 出力単価：0.00024ドル / 1,000トークン

  月額入力費用：
  20,000 × 3 × 0.00006 / 1,000 = 0.0036ドル

  月額出力費用：
  20,000 × 73 × 0.00024 / 1,000 = 0.3504ドル

  月額推論費用：
  0.0036 + 0.3504 = 0.354ドル/月

  料金の参考：https://aws.amazon.com/bedrock/pricing/

  今回は短い質問1回分のログをもとに試算したため、実際の利用では質問の長さや会話履歴によって費用が増える可能性がある。また、無料利用枠やLambda、API Gateway、CloudFront、S3、CloudWatch Logsなどの費用は含めていない。

- AI ツールを使った箇所と、自分で確かめた範囲：

  ChatGPTを利用してAmazon BedrockやTerraformの仕組みを学び、AWSの各サービスの役割やログの意味、月額費用の計算方法を整理した。実際のコマンドの実行、デプロイ、認証の確認、ログの取得は自分で行った。解答の文章化と月額費用の計算にはAIを利用した。

- 気づき・疑問：

  これまでの演習ではLLMやRAG、ツール呼び出しなどを中心に学んできたが、今回はAIアプリケーションを実際に公開するために必要なインフラや認証の仕組みを学ぶことができた。特にTerraformで複数のAWSサービスを一括管理できる点が興味深かった。また、今回の試算では入力よりも出力トークンによる費用が大きく、利用状況に応じたコスト管理も重要だと感じた。

## 片付け

- 片付けの状況：済
- `terraform destroy` の最後の行：
  Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除：
  （スクリプトの最後の行を記入）
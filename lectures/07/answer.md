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

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E36W8UT713LZF6
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-01T06:30:48.848000+00:00 2026/12/01/[$LATEST]b19379f0ee644260b2e22bc25fe325ca Using model: us.amazon.nova-lite-v1:0
2026-12-01T06:30:52.771000+00:00 2026/12/01/[$LATEST]b19379f0ee644260b2e22bc25fe325ca Bedrock response: {"output": {"message": {"content": [{"text": "美味しい味噌汁を作るには、以下のようなポイントがあります。\n\n### 材料\n\n1. **味噌**: 白味噌、赤味噌、合わせ味噌など、お好みの味噌を選びます。\n2. **だし**: かつお節や昆布で取っただしが基本ですが、市販のだしパックでも構いません。\n3. **具材**: 豆腐、海藻類（わかめ、昆布、ひじきなど）、野菜（ネギ、人参、ごぼうなど）、豆類（大豆、枝豆など）など、季節や好みに応じて選びます。\n\n### 作り方\n\n1. **だしを作る**:\n   - **昆布だし**: 昆布を水につけておき、水が温かくなったら火にかけ、昆布を取り出す。\n   - **かつおだし**: かつお節を熱湯にさらし、濁りが出てから火を止める。\n   - **市販のだしパック**: パッケージの指示に従って作る。\n\n2. **味噌を溶かす**:\n   - 鍋にだしを入れて火にかけ、軽く温まったところで味噌を溶かす。味噌は少しずつ加え、溶けたら火を止める。\n\n3. **具材を入れる**:\n   - 鍋に具材を入れ、軽く煮る。具材によって加熱時間は異なります。豆腐は火が通りやすいので最後に入れます。\n\n4. **仕上げ**:\n   - ネギなどの薬味を散らすと風味が増します。\n\n### ポイント\n\n- **味噌の量**: 好みの濃さに調整します。味噌の塩分も考慮してだしの塩加減を調整しましょう。\n- **だしの温度**: 熱すぎると味噌の風味が損なわれるので、温まった程度で味噌を入れるのが理想的。\n- **具材の調理**: 具材によっては下茹でなど、下処理が必要な場合もあります。\n\nこのように、基本的な材料と手順を踏"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 16, "outputTokens": 512, "totalTokens": 528, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-01T06:30:52.789000+00:00 2026/12/01/[$LATEST]b19379f0ee644260b2e22bc25fe325ca REPORT RequestId: bc0db678-d868-43ef-914d-3edef9e6bfe6    Duration: 5772.51 ms    Billed Duration: 6103 ms        Memory Size: 128 MB     Max Memory Used: 90 MB       Init Duration: 330.21 ms
```

- 気づき・疑問：普段ChatGPTなどのチャットAIを使っているときは、どのようにデータがやり取りされているのかが全く分からないが、実際にはログとして様々な情報が残っているということが分かり興味深かった。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
     - 動作：
          - 時刻：2026-12-01T06:30:52
          - 使ったモデル：nova-lite-v1
          - トークン数：inputTokens: 16, outputTokens: 512, totalTokens: 528, cacheReadInputTokenCount: 0, cacheWriteInputTokenCount: 0
          - 実行時間：Duration: 5772.51 ms, Billed Duration: 6103 ms, Init Duration: 330.21 ms
     - 公開範囲：指定のID、指定のメールアドレスのみログインを許可
     - 構成：
          - CloudFront：data.aws_cloudfront_cache_policy.caching_optimized、data.aws_cloudfront_response_headers_policy.security_headers、aws_cloudfront_distribution.website、aws_cloudfront_origin_access_control.website
          - S3：aws_s3_bucket.website、aws_s3_bucket_cors_configuration.website、aws_s3_bucket_policy.website、aws_s3_bucket_public_access_block.website、aws_s3_object.config_js、aws_s3_object.frontend["assets/index-CcxwEGk7.css"]、aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]、aws_s3_object.index_html
          - Cognito：aws_cognito_user.allowed[0]、aws_cognito_user_pool.chatbot、aws_cognito_user_pool_client.chatbot
          - API Gateway：aws_api_gateway_authorizer.cognito、aws_api_gateway_deployment.chatbot、aws_api_gateway_gateway_response.cors["DEFAULT_4XX"]、aws_api_gateway_gateway_response.cors["DEFAULT_5XX"]、aws_api_gateway_integration.chat_post、aws_api_gateway_integration.options["chat"]、aws_api_gateway_integration.options["root"]、aws_api_gateway_integration_response.options["chat"]、aws_api_gateway_integration_response.options["root"]、aws_api_gateway_method.chat_post、aws_api_gateway_method.options["chat"]、aws_api_gateway_method.options["root"]、aws_api_gateway_method_response.options["chat"]、aws_api_gateway_method_response.options["root"]、aws_api_gateway_resource.chat、aws_api_gateway_rest_api.chatbot、aws_api_gateway_stage.prod、
          - Lambda：aws_lambda_function.chat、aws_lambda_permission.api_gateway
          - Bedrock：なし
     - 月額試算：＄2.655/月
          - 1か月の質問数：利用者 100人 × 1日 10回 × 20日 = 20,000回
          - 1回あたりの入力・出力のトークン数：入力：16、出力：512
          - 使ったモデルと入力・出力の単価：
               - モデル：nova-lite-v1
               - 入力・出力の単価：入力：0.06、出力：0.24
          - 推論の月額 = 質問数 ×（入力トークン数 × 入力単価 ＋ 出力トークン数 × 出力単価）= 20,000 ×（16 × 0.06 ＋ 512 × 0.24）/1,000,000 = $2.462
          - Lambda：$0.037
          - API Gateway：$0.020
          - CloudFront：$0.024
          - S3：$0.033
          - CloudWatch Logs：$0.079
- AI ツールを使った箇所と、自分で確かめた範囲：AIツールの使用なし
- 気づき・疑問：試算したり実績値を算出するのに、色々な情報が必要になるため、実行時のデータやログの情報などをきちんと整備して取得収集できるようにする必要があると感じた。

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

- 片付けの状況：済
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-XXXXXXXXXXXX-us-east-1 を削除しました。

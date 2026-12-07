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
- STEP 4 の `cloudfront_distribution_id`：`E3RYF66I9F1YK1`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-07T06:44:13.098000+00:00 2026/12/07/[$LATEST]56bbb5615a384107bcc4e8386db5c28f Using model: us.amazon.nova-lite-v1:0
2026-12-07T06:44:15.630000+00:00 2026/12/07/[$LATEST]56bbb5615a384107bcc4e8386db5c28f Switching to the shared Bedrock role (temporary, for lecture 7): arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock
2026-12-07T06:44:17.243000+00:00 2026/12/07/[$LATEST]56bbb5615a384107bcc4e8386db5c28f Bedrock response: {"output": {"message": {"content": [{"text": "Terraformは、クラウドサービスやオンプレミスのインフラストラクチャを一元管理するためのツールです。インフラストラクチャをコードとして記述し、変更を効率的に適用・管理・バージョン管理することができます。デクラレーション的に構成を定義し、自動化による運用をサポートします。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 11, "outputTokens": 71, "totalTokens": 82, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T06:44:17.260000+00:00 2026/12/07/[$LATEST]56bbb5615a384107bcc4e8386db5c28f REPORT RequestId: b2849816-a12f-4b2e-a45d-3b9c197a6367    Duration: 6034.70 ms    Billed Duration: 6392 ms    Memory Size: 128 MB Max Memory Used: 92 MB  Init Duration: 356.73 ms
2026-12-07T06:44:37.944000+00:00 2026/12/07/[$LATEST]56bbb5615a384107bcc4e8386db5c28f Using model: us.amazon.nova-lite-v1:0
2026-12-07T06:44:38.668000+00:00 2026/12/07/[$LATEST]56bbb5615a384107bcc4e8386db5c28f Bedrock response: {"output": {"message": {"content": [{"text": "AWS Lambda is a serverless computing service provided by Amazon Web Services (AWS) that enables you to run code without provisioning or managing servers. It allows you to execute code in response to events, automatically scaling your applications by running the code only when needed and charging you only for the compute time you consume."}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 97, "outputTokens": 63, "totalTokens": 160, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T06:44:38.670000+00:00 2026/12/07/[$LATEST]56bbb5615a384107bcc4e8386db5c28f REPORT RequestId: 8719da82-55ec-4296-b4bc-4a3077c82a3f    Duration: 727.06 ms Billed Duration: 728 ms Memory Size: 128 MB Max Memory Used: 92 MB
2026-12-07T06:44:46.121000+00:00 2026/12/07/[$LATEST]56bbb5615a384107bcc4e8386db5c28f Using model: us.amazon.nova-lite-v1:0
2026-12-07T06:44:47.947000+00:00 2026/12/07/[$LATEST]56bbb5615a384107bcc4e8386db5c28f Bedrock response: {"output": {"message": {"content": [{"text": "AWS Lambda and Amazon Elastic Compute Cloud (EC2) are two different services that serve different purposes.\n\nAWS Lambda is a serverless computing service that allows you to run code in response to events, without having to manage servers. It automatically scales your applications by running the code only when needed and charges you only for the compute time you consume. Lambda is ideal for running short-lived, event-driven workloads that require minimal management.\n\nOn the other hand, Amazon EC2 is a web service that provides resizable compute capacity in the cloud. It allows you to choose from a wide range of operating systems and hardware configurations, giving you complete control over your computing resources. With EC2, you are responsible for managing the underlying infrastructure, including server provisioning, patching, and scaling.\n\nIn summary, AWS Lambda is best suited for event-driven workloads that require minimal management, while Amazon EC2 is ideal for applications that require more control over the underlying infrastructure and long-running workloads."}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 177, "outputTokens": 200, "totalTokens": 377, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T06:44:47.949000+00:00 2026/12/07/[$LATEST]56bbb5615a384107bcc4e8386db5c28f REPORT RequestId: 1ea8b0e4-0b89-40af-80e2-d263f470f72a    Duration: 1827.55 ms    Billed Duration: 1828 ms    Memory Size: 128 MB Max Memory Used: 92 MB
2026-12-07T06:45:02.517000+00:00 2026/12/07/[$LATEST]56bbb5615a384107bcc4e8386db5c28f Using model: us.amazon.nova-lite-v1:0
2026-12-07T06:45:03.266000+00:00 2026/12/07/[$LATEST]56bbb5615a384107bcc4e8386db5c28f Bedrock response: {"output": {"message": {"content": [{"text": "Amazon CloudFront es un servicio de entrega de contenido (CDN) que acelera la distribución de contenido estático y dinámico de aplicaciones web. Utiliza una red global de puntos de presencia (PoP) para servir el contenido a los usuarios de manera rápida y eficiente, reduciendo la latencia y mejorando la experiencia del usuario."}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 399, "outputTokens": 69, "totalTokens": 468, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T06:45:03.268000+00:00 2026/12/07/[$LATEST]56bbb5615a384107bcc4e8386db5c28f REPORT RequestId: 814f8c41-40f3-4013-bb91-44d3a4b9191e    Duration: 750.66 ms Billed Duration: 751 ms Memory Size: 128 MB Max Memory Used: 92 MB
```

- 気づき・疑問：
  - In STEP 1 the `converse` test returned `ThrottlingException` (`Too many tokens per day`), so the account's own Bedrock quota was 0. The app still worked because the Lambda switched to the shared Bedrock role; the `Switching to the shared Bedrock role` line appears only on the first call of each execution environment.
  - The first request took 6.0 s (`Init Duration` 357 ms plus a failed call to the account's own Bedrock, the `AssumeRole` and the real call). Warm requests took 0.7–1.8 s, and the time grew with the number of output tokens (200 output tokens → 1.8 s).
  - I asked questions in Japanese, English and Spanish, and the second English question used the conversation history. `inputTokens` grew from 11 to 97, 177 and 399 because the whole history is sent again every turn, so a long conversation costs more even when the new question is short.
  - Reading the plan before `apply` was useful: the `aws_lambda_function.chat` block shows the runtime, the 30 s timeout, the 128 MB memory and which model and role the function will use before anything exists.

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展2（2-1 まで。2-2 は未実施）
- やったこと：
  - 基礎: completed STEP 1–5, checked the logs, the public scope and the resources (`terraform state list`), and estimated the monthly cost.
  - 実装: changed `model_id` from `us.amazon.nova-lite-v1:0` to `us.amazon.nova-micro-v1:0`, read the plan, applied it, compared the same questions, then reverted it.
  - 発展1: changed `simplechat/lambda/index.py` to call the Gemini API (`gemini-3.5-flash-lite`) with `urllib.request`, passed the API key through AWS Secrets Manager, deployed and tested it, then reverted it to Bedrock.
  - 発展2 (2-1): added the alias `live` (`lambda_alias.tf`, `publish = true`, API Gateway → alias), released a Green version (Nova Micro) as a 10% canary, switched to it, rolled back with Terraform and with the AWS CLI, and checked the drift with `terraform plan`.
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作:
    - 2026-12-07 06:44–06:45 UTC, `Using model: us.amazon.nova-lite-v1:0` through the shared Bedrock role.
    - 4 questions: input/output tokens 11/71, 97/63, 177/200, 399/69; all `stopReason: end_turn`.
    - Duration: 6034.70 ms on the cold start (`Init Duration` 356.73 ms), then 727.06, 1827.55 and 750.66 ms. Max memory used was 92 MB of 128 MB.
  - 公開範囲:
    - Anyone with the CloudFront URL can load the static page (HTML/JS), but nothing else works without signing in.
    - Calling the API without a Cognito token returns `401` from API Gateway, and the Lambda is not even invoked.
    - Sign-up is disabled: the only user is the address in `allowed_emails`, created by Terraform (`aws_cognito_user.allowed[0]`).
    - The S3 bucket is private and only CloudFront can read it (OAC + public access block). The Lambda can be called only by API Gateway (`aws_lambda_permission`) or with IAM credentials.
  - 構成 (role → resources from `terraform state list`):
    - 画面の配信: `aws_cloudfront_distribution.website`, `aws_cloudfront_origin_access_control.website`
    - 画面ファイルの保存: `aws_s3_bucket.website` (+ policy/CORS/public access block), `aws_s3_object.index_html`, `aws_s3_object.config_js`, `aws_s3_object.frontend["assets/..."]`
    - 認証: `aws_cognito_user_pool.chatbot`, `aws_cognito_user_pool_client.chatbot`, `aws_cognito_user.allowed[0]`
    - API の入口: `aws_api_gateway_rest_api.chatbot`, `aws_api_gateway_resource.chat`, `aws_api_gateway_method.chat_post`, `aws_api_gateway_integration.chat_post`, `aws_api_gateway_authorizer.cognito`, `aws_api_gateway_deployment.chatbot`, `aws_api_gateway_stage.prod`, OPTIONS/CORS resources
    - アプリの処理: `aws_lambda_function.chat`, `aws_iam_role.chat_lambda`, `aws_lambda_permission.api_gateway`
    - 回答の生成: `aws_iam_role_policy.chat_lambda_bedrock` (`bedrock:InvokeModel` + `sts:AssumeRole` for the shared role); the model is chosen by the `MODEL_ID` environment variable
    - ログ: `aws_cloudwatch_log_group.chat_lambda` (retention 7 days), `aws_iam_role_policy_attachment.chat_lambda_basic`
  - 月額試算 (before the free tier):
    - Assumption: 100 users × 10 questions × 20 days = 20,000 questions/month.
    - Tokens per question: about 170 input / 100 output (average of the 4 logged requests, which include history).
    - Nova Lite on-demand price (Bedrock pricing page): $0.06 per 1M input tokens, $0.24 per 1M output tokens.
    - Inference: 20,000 × (170 × $0.06/1M + 100 × $0.24/1M) = 20,000 × $0.0000342 ≈ **$0.68/month**.
    - Other services, rough estimate:
      - Lambda: 20,000 requests × ~1 s × 128 MB ≈ $0.05.
      - API Gateway REST: $3.50/1M requests ≈ $0.07.
      - CloudWatch Logs: ~60 MB ingested ≈ $0.03.
      - CloudFront + S3: a few cents.
      - Cognito: 100 MAU, within the free tier; about $0.55 without it.
    - Total: about **$1.5/month**, so the cost is driven more by the number of users and by long conversation histories than by the infrastructure.
- AI ツールを使った箇所と、自分で確かめた範囲：
- 気づき・疑問：
  - The plan was the most useful safety check. For every change I compared the expected numbers in problem.md with the plan (`36 / 0 / 0`, `0 / 1 / 0`, `1 / 1 / 0`, `0 / 1 / 1`, `3 / 3 / 2`, `0 / 2 / 0`) before applying.
  - `terraform.tfvars` is not in Git, so the real state of the system depends on a file that only exists in my Codespace. If the Codespace is lost, the values have to be rewritten by hand before the next `plan`.

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`terraform.tfvars` `model_id = "us.amazon.nova-lite-v1:0"` → `"us.amazon.nova-micro-v1:0"`. I wanted to see whether a cheaper and smaller model is good enough for short questions and how the change appears in the plan.
- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.` Only `aws_lambda_function.chat` is updated in-place, and only `"MODEL_ID" = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"` changes inside `environment` (the output `model_id` changes too). The apply result was `Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`
- 変更の前後の結果（同じ質問での違い）：
  - 「Terraformとは何ですか？3行で説明してください。」:
    - Lite: 3 sentences, 11 input / 71 output tokens.
    - Micro: only 2 long sentences, so it did not follow "3行"; 11 input / 87 output tokens.
  - "What is AWS Lambda? Answer in two sentences." (asked without history):
    - Lite: 727 ms with history.
    - Micro: 2 correct sentences with examples (S3, DynamoDB), 59 output tokens, 541.62 ms.
  - Micro was a little faster and cheaper, but it followed the format instruction less precisely in Japanese.
- 戻し方と、戻した結果：I wrote `model_id = "us.amazon.nova-lite-v1:0"` back in `terraform.tfvars` (it is not in Git, so `git restore` cannot do it) and ran plan/apply again:
  - Plan: `"us.amazon.nova-micro-v1:0" -> "us.amazon.nova-lite-v1:0"`, `Plan: 0 to add, 1 to change, 0 to destroy.`
  - Apply: `Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`
  - The next `terraform plan` showed `No changes. Your infrastructure matches the configuration.`

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：Gemini API `POST https://generativelanguage.googleapis.com/v1beta/models/gemini-3.5-flash-lite:generateContent` (`model_id = "gemini-3.5-flash-lite"` in `terraform.tfvars`, passed as `MODEL_ID`).
- API の仕様（認証・リクエストとレスポンスの形）：
  - 認証: header `x-goog-api-key: <key>`. Bedrock instead uses the Lambda execution role (IAM).
  - Request: `{"contents": [{"role": "user" | "model", "parts": [{"text": ...}]}], "generationConfig": {"maxOutputTokens": 512, "temperature": 0.7, "topP": 0.9}}`. The UI history keeps the role `assistant`, and only the request to Gemini converts it to `model`.
  - Response: the text is in `candidates[0].content.parts[].text`, the end reason in `candidates[0].finishReason` (`STOP`), and the tokens in `usageMetadata` (`promptTokenCount`, `candidatesTokenCount`, `totalTokenCount`).
  - Gemini 3.5 also returns a `thoughtSignature` inside the part, so the code joins only the `text` of parts that are not `thought` parts, and it raises an error with the `finishReason` if the text is empty.
- API キーの渡し方：
  - I saved the key with the AWS CLI (`aws secretsmanager create-secret --name simplechat/gemini-api-key ...`), outside Terraform, so the value is never in the code, Git or the state.
  - `lambda.tf` adds three things:
    - `data "aws_secretsmanager_secret"` (reads only the ARN)
    - an `aws_iam_role_policy` that allows `secretsmanager:GetSecretValue` only on that secret
    - the environment variable `GEMINI_SECRET_ARN`
  - `index.py` reads the key once with `get_secret_value` and keeps it in a global variable for the next requests.
- 観測した失敗と、その原因・修正の根拠：
  1. Creating the secret failed with `ParamValidation: Invalid length for parameter SecretString, value: 0`. Cause: `read` and `create-secret` were pasted as one line, so `read` took the empty Enter of the pasted line instead of the key. Fix: run `read` alone, check the length (53), then run `create-secret` separately.
  2. The minimal `curl` from the Codespace returned `HTTP 403 PERMISSION_DENIED`. Cause: I read the key with `aws secretsmanager get-secret-value`, but the course `Student` role has no `secretsmanager:GetSecretValue` (it can create the secret but not read it: `AccessDeniedException`), so the header was empty. The same key from my local `.env` returned `HTTP 200` (`usageMetadata` 7 / 5 tokens). Only the Lambda role needs to read the secret, so I gave that permission only to the Lambda role and limited it to this one secret ARN.
  3. Plan check: `aws_iam_role_policy.chat_lambda_gemini_secret will be created`, `aws_lambda_function.chat will be updated in-place`, `Plan: 1 to add, 1 to change, 0 to destroy.` → `Apply complete! Resources: 1 added, 1 changed, 0 destroyed.`
- 動作の結果（Lambda のログなど）：
  - The same 3 questions worked from the app, and every response had `finishReason: STOP`. The Japanese answer followed "3行" exactly.

    ```text
    2026-12-07T06:57:53.012000+00:00 ... Using model: gemini-3.5-flash-lite
    2026-12-07T06:57:54.512000+00:00 ... Gemini response: {"candidates": [{"content": {"parts": [{"text": "Terraformとは、複数のクラウド上のサーバーやネットワークなどのインフラ構築を、コードで一元管理できるツールです。\n人間が手動で設定する代わりに、コードを実行するだけで自動かつ同じ状態を正確に再現できます。\nAWSやAzureなど異なるクラウド環境にも対応しており、「IaC（Infrastructure as Code）」の代表的なツールとして広く使われています。", "thoughtSignature": "..."}], "role": "model"}, "finishReason": "STOP", "index": 0}], "usageMetadata": {"promptTokenCount": 13, "candidatesTokenCount": 77, "totalTokenCount": 90, ...}, "modelVersion": "gemini-3.5-flash-lite", ...}
    2026-12-07T06:57:54.515000+00:00 ... REPORT ... Duration: 3219.09 ms    Billed Duration: 3551 ms    Memory Size: 128 MB Max Memory Used: 92 MB  Init Duration: 331.38 ms
    2026-12-07T06:58:07.012000+00:00 ... Gemini response: ... "usageMetadata": {"promptTokenCount": 102, "candidatesTokenCount": 42, "totalTokenCount": 144, ...}
    2026-12-07T06:58:07.014000+00:00 ... REPORT ... Duration: 681.30 ms Billed Duration: 682 ms Memory Size: 128 MB Max Memory Used: 93 MB
    2026-12-07T06:58:15.159000+00:00 ... Gemini response: ... "usageMetadata": {"promptTokenCount": 163, "candidatesTokenCount": 58, "totalTokenCount": 221, ...}
    2026-12-07T06:58:15.161000+00:00 ... REPORT ... Duration: 608.04 ms Billed Duration: 609 ms Memory Size: 128 MB Max Memory Used: 93 MB
    ```

  - Cold start 3.2 s (it includes reading the secret), warm 0.6–0.7 s, which is similar to Nova Lite.
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：
  - I reverted the code with a revert commit (`simplechat/lambda/index.py` and `lambda.tf` are back to the original; `git diff` against the start is empty) and set `model_id = "us.amazon.nova-lite-v1:0"`.
  - Plan: `aws_iam_role_policy.chat_lambda_gemini_secret will be destroyed`, `aws_lambda_function.chat will be updated in-place`, `Plan: 0 to add, 1 to change, 1 to destroy.` Apply: `Apply complete! Resources: 0 added, 1 changed, 1 destroyed.`
  - The next question logged `Using model: us.amazon.nova-lite-v1:0`.
  - The secret `simplechat/gemini-api-key` is still in Secrets Manager and will be deleted at cleanup.

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
  - Switch only if all of these hold:
    1. Green has 0 errors (no `Error:` line, every invoke returns 200).
    2. Green's warm average `Duration` (excluding cold starts) is no more than 2× Blue's.
    3. Every Green answer ends with `stopReason: end_turn`, not `max_tokens`.
  - If Green gets fewer than 3 calls, I call the alias 30 more times before deciding.
  - Otherwise roll back.
- 2-1 Green の変更：One change only: `model_id = "us.amazon.nova-micro-v1:0"` (Blue is version 1 with Nova Lite, Green is version 2 with Nova Micro), with `stable_version = "1"` and `canary_weight = 0.1`.
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
  - エイリアス化: `Plan: 3 to add, 3 to change, 2 to destroy.`
    - Alias created.
    - `aws_api_gateway_integration.chat_post` and `aws_api_gateway_stage.prod` updated, and `aws_api_gateway_deployment.chatbot` replaced.
    - `aws_lambda_permission.api_gateway` replaced (qualifier `live`).
    - `aws_lambda_function.chat` gets `publish = true`.
    - First version = `1`.
  - カナリア: `Plan: 0 to add, 2 to change, 0 to destroy.` (`aws_lambda_alias.live` adds `routing_config`, `aws_lambda_function.chat` gets the new env and version `2`)
  - 切り替え: `Plan: 0 to add, 1 to change, 0 to destroy.` (`function_version = "1" -> "2"`, `routing_config` removed)
  - 切り戻し: `Plan: 0 to add, 1 to change, 0 to destroy.` (`function_version = "2" -> "1"`)
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
  - 1st round of 30 calls: `28 1` / `2 2`. Green got fewer than 3, so I ran a 2nd round of 30: `25 1` / `5 2`. Total: v1 = 53, v2 = 7 (≈12%).
  - Logs, grouped by the `[1]` / `[2]` in the log stream name:

    | version | model | responses | `end_turn` | errors | warm avg (min–max) | cold start | avg output tokens |
    |---|---|---|---|---|---|---|---|
    | 1 (Blue) | nova-lite | 53 | 53 | 0 | 600.2 ms (391.4–1250.9) | 5072.08 ms | 64.6 |
    | 2 (Green) | nova-micro | 6 in the log window | 6 | 0 | 416.6 ms (376.5–457.3) | 5652.77 ms | 46.0 |

  - In the logs, the `Using model:` lines show `us.amazon.nova-lite-v1:0` on stream `[1]` and `us.amazon.nova-micro-v1:0` on stream `[2]`.
- 2-1 切り替えたか、切り戻したか、その理由：
  - I switched. Green met every criterion: 0 errors, warm time 0.69× Blue, all `end_turn`, and at least 3 samples.
  - After the switch, 30 calls returned `30 2`.
  - Then I rolled back to version 1 as the exercise asks, as if a problem had been found after the switch. 10 calls returned `10 1`.
  - Note: "Hello" is too easy to show a quality difference. In 実装, Nova Micro followed the "3行" instruction less well, so in a real release I would add a criterion on answer quality with a fixed set of questions.
- 2-1 切り戻しにかかった時間：
  - Through Terraform (`plan -out` + `apply`): 31 s.
  - Directly with `aws lambda update-alias`: 1.3 s (`real 0m1.292s`).
  - No version was rebuilt in either case; the alias only points to the old version again.
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
  - After `aws lambda update-alias --function-name simplechat-chat --name live --function-version 2`, `terraform plan` showed `# aws_lambda_alias.live will be updated in-place`, `~ function_version = "2" -> "1"`, `Plan: 0 to add, 1 to change, 0 to destroy.`
  - I aligned to the code: applied it (`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`), and the next plan showed `No changes.`
  - Reason: the code (`terraform.tfvars`) is the source of truth that the next person or the next apply will use. If the CLI change were left in place, the next unrelated `apply` would silently undo it.
  - If an emergency CLI rollback is the correct state, the right follow-up is to write the same value into `stable_version` right away so that code and reality match again.
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：後で行う（予定の時期：2026-12-14 までに）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：

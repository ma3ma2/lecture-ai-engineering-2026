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
- STEP 4 の `cloudfront_distribution_id`：EYJJQY52GB3G4
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-11-30T12:48:13.559000+00:00 2026/11/30/[$LATEST]6d5d8834248444a484a3772f259f22f8 Using model: us.amazon.nova-lite-v1:0
2026-11-30T12:48:16.155000+00:00 2026/11/30/[$LATEST]6d5d8834248444a484a3772f259f22f8 Bedrock response: {"output": {"message": {"content": [{"text": "\"Bedrock Chatbot\" という用語は、特に特定の製品やサービスを指すものとして広く認識されているわけではありませんが、いくつかの解釈の仕方があります。\n\n1. **AWS Bedrock**: Amazon Web Services (AWS) が提供するサービスで、機械学習モデルを開発・デプロイするためのプラットフォームです。もし \"Bedrock Chatbot\" というものが存在するとすれば、AWS Bedrock を利用して構築されたチャットボットを指す可能性があります。これは、自然言語処理や対話型AIのモデルを簡単にデプロイできるようにするツールやサービスのことです。\n\n2. **一般的な用語**: もし \"Bedrock Chatbot\" が一般的な用語として使われている場合、それはおそらくチャットボットの基盤技術や基盤フレームワークを指すでしょう。この場合、Chatbot の開発における基礎となる重要な技術やコンポーネントを指すかもしれません。\n\n3. **特定の製品名**: 場合によっては、特定の企業や開発者が独自の製品として \"Bedrock Chatbot\" と呼ぶこともあります。その場合は、その製品の詳細や機能について、その製品を開発・販売している企業から直接情報を得る必要があります。\n\nもし具体的な製品やサービスに関する情報が必要な場合は、開発元や提供元の企業のウェブサイトや公式ドキュメントを参照することをお勧めします。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 8, "outputTokens": 307, "totalTokens": 315, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-11-30T12:48:16.160000+00:00 2026/11/30/[$LATEST]6d5d8834248444a484a3772f259f22f8 REPORT RequestId: 9d632284-d4fb-4921-a514-7dbd513ab836       Duration: 4340.85 ms    Billed Duration: 4713 ms        Memory Size: 128 MB     Max Memory Used: 91 MB  Init Duration: 371.31 ms
2026-11-30T12:48:40.952000+00:00 2026/11/30/[$LATEST]6d5d8834248444a484a3772f259f22f8 Using model: us.amazon.nova-lite-v1:0
2026-11-30T12:48:44.091000+00:00 2026/11/30/[$LATEST]6d5d8834248444a484a3772f259f22f8 Bedrock response: {"output": {"message": {"content": [{"text": "チャットボットの仕組みは多岐にわたり、その複雑さはチャットボットの目的、機能、開発プラットフォームによって大きく異なります。以下に一般的なチャットボットの仕組みをいくつか紹介します。\n\n### 1. 自然言語処理 (NLP)\nチャットボットはユーザーからのテキスト入力を自然言語処理技術を使って理解します。これには主に以下のステップが含まれます：\n\n- **テキスト解析**: ユーザーの入力を単語やフレーズに分解します。\n- **意図認識**: ユーザーの意図や質問の種類を特定します（例：情報の問い合わせ、商品の検索など）。\n- **エンティティ認識**: ユーザーの入力から重要な情報（例：製品名、日付、場所など）を抽出します。\n\n### 2. 意図と応答の生成\n意図とエンティティを理解した後、チャットボットは以下のステップで適切な応答を生成します：\n\n- **応答生成**: 意図と抽出されたエンティティに基づいて適切な応答を生成します。これは事前に定義された応答パターンから作ることも、機械学習モデルを使って動的に生成することもできます。\n- **対話管理**: 会話のコンテキストを管理し、前の応答と現在の入力の関係を考慮して適切な応答を生成します。\n\n### 3. 機械学習とデータ駆動型アプローチ\n高度なチャットボットは機械学習モデルを利用して、より自然で人間らしい会話を実現します。\n\n- **トレーニングデータ**: チャットボットは多くの会話データを使ってトレーニングされます。これにより、多様なユーザーの入力に適切に対応できるようになります。\n- **モデルの学習**: データを使って学習モデルを訓練し、意図認識や応答生成を改善します。\n- **継続的な学習**: ユーザーからのフィードバックや新たなデータを使って、モデルを継続的に改善します。\n\n### 4. プラットフォームとツール\nチャットボットは様々なプラットフォームやツールを使って開発・デプロイされます。\n\n- **開発フレームワーク**: Dialogflow、"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 335, "outputTokens": 512, "totalTokens": 847, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-11-30T12:48:44.100000+00:00 2026/11/30/[$LATEST]6d5d8834248444a484a3772f259f22f8 REPORT RequestId: b0279943-6eb7-46bb-8f4d-baebcc41d17b       Duration: 3148.10 ms    Billed Duration: 3149 ms        Memory Size: 128 MB     Max Memory Used: 91 MB
```

- 気づき・疑問：planで作成されるリソースと権限を確認してからapplyすると、何がAWSに作られるか把握しやすかった。ログイン前のAPIは401になり、認証が必要なことも確認できた。一方、2回目の回答は max_tokens で途中で切れており、回答の長さをどう調整するのがよいか気になった。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展1
- やったこと：ログイン後の画面で質問への回答を確認し、未ログイン時のAPIの応答、Lambdaのログ、構成、Bedrockの料金を調べて月額を試算した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-11-30 12:48 UTCごろ、ログイン後の画面で質問への回答を確認した。Lambdaログではモデル `us.amazon.nova-lite-v1:0` による2回の応答があり、1回目は入力8・出力307トークン、実行時間4340.85 ms、2回目は入力335・出力512トークン、実行時間3148.10 msだった。2回目は `stopReason: "max_tokens"` で回答が途中で切れた。
  - 公開範囲：ログイン前でも画面は開けるが、チャットの利用にはCognitoでのログインが必要。ログイン画面に「Create Account」タブはなく、設定した `allowed_emails` のアドレスだけがログインできる。未ログインでAPIを呼ぶと `HTTP/2 401` が返った。公開URLは記載しない。
  - 構成：CloudFrontが画面を配信し、S3が画面ファイルを保存する。Cognitoが利用者を認証し、API GatewayがAPIの入口となる。Lambdaがチャットを処理してBedrockのNova Liteを呼び出し、CloudWatch Logsに実行記録を残す。関連リソースは `terraform state list` でも確認した。
  - 月額試算：1人が1日10回、月20日質問する場合を仮定し、月200回とした。ログの2回目を代表値として、1回あたり入力335・出力512トークンと仮定する。AWSの料金表で確認した米国東部（バージニア北部）・Standard TierのAmazon Nova Liteの単価は、100万トークンあたり入力USD 0.06、出力USD 0.24。推論費用は `200 × (335 × 0.06 + 512 × 0.24) ÷ 1,000,000 = USD 0.028596`、約USD 0.029／月。参考として、100人が同じ頻度で使う仮定では月20,000回、約USD 2.86／月となる。ただし、現在100人がログインできる設定という意味ではない。無料利用枠を差し引く前の推論費用のみの概算で、Lambda・API Gateway・CloudFront・S3・CloudWatch Logsなどの料金は含まない。トークン数も毎回同じとは限らない。料金の参照先：[Amazon Bedrockの料金ページ](https://aws.amazon.com/bedrock/pricing/)。
- AI ツールを使った箇所と、自分で確かめた範囲：AIツールを、演習結果の整理と月額試算の計算・文章化に使った。plan・apply・curl・Lambdaログの実行結果に加え、ログイン後の画面で回答が表示されること、ログイン前の画面に新規登録タブがないこと、`terraform state list` による構成、AWSの料金表のモデル・リージョン・単価を自分で確認した。
- 気づき・疑問：月200回の想定ではNova Liteの推論費用は小さいが、試算にはCloudFrontやLambdaなどの費用を含めていない。アプリ全体の月額を見積もるには、それぞれのサービスの利用量をどう仮定すればよいかわからなかった。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`terraform.tfvars` の `model_id` をNova LiteからNova Microに変更し、同じ質問への回答を比較した。
- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.`。`aws_lambda_function.chat` がin-placeで更新され、環境変数 `MODEL_ID` が `us.amazon.nova-lite-v1:0` から `us.amazon.nova-micro-v1:0` に変わった。
- 変更の前後の結果（同じ質問での違い）：「Bedrock Chatbotって何ですか？」で比較した。Liteは3つの解釈を番号付きで説明し、Microは特定の製品名とは限らないことと、チャットボット一般の仕組みを文章で説明した。変更後のログで `Using model: us.amazon.nova-micro-v1:0` を確認した。
- 戻し方と、戻した結果：`model_id` をNova Liteに戻し、planで `MODEL_ID` のMicroからLiteへの更新（`Plan: 0 to add, 1 to change, 0 to destroy.`）を確認して適用した。一番新しい実行のログで `Using model: us.amazon.nova-lite-v1:0` を確認した。最後に `terraform plan` を実行し、`No changes. Your infrastructure matches the configuration.` と表示された。


### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：Gemini APIの `gemini-3.5-flash-lite`。
- API の仕様（認証・リクエストとレスポンスの形）：`generateContent` にPOSTし、APIキーを `x-goog-api-key` ヘッダーで渡した。リクエストは `contents` に発言を入れ、会話履歴の `assistant` はGemini向けの `model` に変換した。回答は `candidates[0].content.parts[0].text` から取り出し、画面には従来と同じ形式で返した。
- API キーの渡し方：キーをSecrets Managerの `simplechat/gemini-api-key` に保存した。LambdaにはシークレットのARNと、そのシークレットだけを読む `secretsmanager:GetSecretValue` 権限を設定し、実行時にキーを取得した。キーの値はTerraformやGitに書いていない。
- 観測した失敗と、その原因・修正の根拠：APIの呼び出しエラーは観測しなかった。ただし、回答にはRAGや社内データ連携など、このアプリに実装されたとは確認していない機能への言及があったため、動作確認の結果としてそれらを実装済みとは記録しなかった。
- 動作の結果（Lambda のログなど）：Codespaceからの最小リクエストで回答が返った。アプリでも質問への回答と、続く質問への3行の要約が返った。ログで `Using model: gemini-3.5-flash-lite` を確認した。1回目は入力9・出力559トークン、2回目は入力581・出力72トークンだった。
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：Gemini対応のコードとTerraform設定を戻し、`model_id` を `us.amazon.nova-lite-v1:0` に戻した。planは `Plan: 0 to add, 1 to change, 1 to destroy.` で、Lambdaの更新とGemini用IAMポリシーの削除を確認して適用した。質問後のログで `Using model: us.amazon.nova-lite-v1:0` を確認し、最後の `terraform plan` は `No changes.` だった。


### 発展2 の記録

<!-- 発展2 まで進めたら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット <STATE_BUCKET> を削除しました。


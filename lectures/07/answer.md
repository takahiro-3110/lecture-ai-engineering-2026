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
      + source_code_hash               = ""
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
     元の出力を見つけられなかった。代わりに `terraform state list` を実行し、参照用データ8件を除く36件の管理対象リソースがstateに登録されていることを確認した。
- STEP 4 の `cloudfront_distribution_id`：`EBDLILVL43ZEJ`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-08T09:26:27.828000+00:00 2026/12/08/[$LATEST]<LOG_STREAM_ID> Using model: us.amazon.nova-lite-v1:0
2026-12-08T09:26:31.286000+00:00 2026/12/08/[$LATEST]<LOG_STREAM_ID> Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできるでしょうか？質問や話したいことがありましたら、どうぞお知らせください。元気ですか？"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 31, "totalTokens": 33, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-08T09:26:31.288000+00:00 2026/12/08/[$LATEST]<LOG_STREAM_ID> REPORT RequestId: <REQUEST_ID>    Duration: 5214.81 ms    Billed Duration: 5548 ms    Memory Size: 128 MB    Max Memory Used: 92 MB    Init Duration: 332.29 ms
```

- 気づき・疑問：
     Terraformの操作に慣れておらず、どのログを残しておくべきか分からないまま作業を進めたため、apply完了時のログを見失った。生成AIに確認方法を相談し、`terraform state list` を自分で実行して管理対象リソースの数を確認した。今後は、必要な実行結果をその都度記録しておきたい。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：
   - AWSへのチャットアプリのデプロイ、動作・認証・リソース構成の確認、月額費用の試算
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
    - ### 動作
      - 2026年12月8日18時26分（日本時間）に、チャットアプリから質問を送り、回答が返ることを確認した。
      - Lambdaのログから、以下の結果を確認した。
        - 使用モデル：Amazon Nova Lite
        - 入力トークン数：2
        - 出力トークン数：31
        - 実行時間：5,214.81 ms
        - 最大メモリ使用量：92 MB

    - ### 公開範囲
      - 画面はURLを知っていればアクセスできるが、ログインできるのは事前に登録された利用者に限られ、画面からの新規登録はできない。
      - 未認証の状態でAPIにリクエストを送ったところ、HTTP 401が返り、アクセスが拒否されることを確認した。

    - ### 公開範囲
      - 画面はURLを知っていればアクセスできるが、ログインできるのは事前に登録された利用者に限られ、画面からの新規登録はできない。
      - 未認証の状態でAPIにリクエストを送ったところ、HTTP 401が返り、アクセスが拒否されることを確認した。

    - ### 構成
      ※ terraform state list を実行し、36個の管理対象リソースを確認した。各サービスの役割は以下のとおりである。
      ※ 以下リソースはTerraformで構築・管理している。
      - CloudFront・S3：画面の配信・保存
      - Cognito：利用者の認証
      - API Gateway：APIの入口
      - Lambda：質問の処理
      - Bedrock：AIによる回答生成
      - CloudWatch Logs：実行ログの保存
      - IAM：アクセス権限の管理
  
    - ### 月額試算
      - 利用者100人が1日10回、月20日利用すると仮定し、月間質問数を20,000回とした。
      - 2026年12月13日にAmazon Bedrockの公式料金ページを確認した。米国東部（バージニア北部）の地理的クロスリージョン推論・Standard TierにおけるAmazon Nova Liteの料金は、100万トークンあたり入力0.06ドル、出力0.24ドルであった。
      - 実測した入力2トークン、出力31トークンを用いて計算した。
      - 20,000 ×（2 × 0.06 ＋ 31 × 0.24）÷ 1,000,000 ＝ 0.1512ドル/月
      - 短い質問での実測値を用いたため、質問が長くなったり、会話を続けたりすると費用は増加すると考えられる。なお、推論料金のみの試算であり、他のAWSサービスの料金や無料利用枠は考慮していない。
      - 参照：https://aws.amazon.com/jp/bedrock/pricing/
     
- AI ツールを使った箇所と、自分で確かめた範囲：
  - ChatGPTにAWSの認証エラーへの対処、ログの読み取り、apply完了時のログが見つからない場合の確認方法、演習記録の整理を相談した。
  - コマンドは自分で実行し、planの出力、stateの一覧、未認証のAPI応答、Lambdaのログを取得した。
- 気づき・疑問：
  - チャットアプリの構築・運用方法を学ぶという演習の目的は理解できた。実際のサービスとして、考える際には利用者の目的、利用者の属性を考える必要があると感じた。
  - 実際に使ってみると、天気についての質問に2023年の情報をもとにした回答が返ってきたり、入力途中にEnterキーを押して意図せず送信してしまったりすることがあった。
  - 利用目的によって、求められる回答の正確性や情報の新しさ、操作性、必要な機能は異なる。また、利用者数や利用頻度、AIモデルの選択によって運用費用も変わる。機能の必要性や費用対効果を判断するためにも、システムを構築する前に利用者や利用目的を明確にすることが重要だと感じた。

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

- 片付けの状況：後で行う（予定の時期：近日中）→Codespacesの接続障害により、AWSリソースの片付けを実施できておりません。環境の復旧後、速やかに片付けを行う予定です。ブラウザの変更、Codespacesの再起動、VS CodeおよびGitHub CLIからの接続を試しましたが、復旧できていない状況です。
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：

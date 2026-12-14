# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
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
      + source_code_hash               = "Tf6GROGmQBBqqxUwDNYKYvaOQ3gnNySAVtzR1s0yOrA="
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
//*applyの出力結果を保存し忘れており、ログも取っていなかったため、出力結果を失いました。申し訳ございません。
- STEP 4 の apply の最後の行： 
The given plan file can no longer be applied because the state
│ was changed by another operation after the plan was created.
- STEP 4 の `cloudfront_distribution_id`：


- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
rm (lec07) $ aws logs tail "/aws/lambda/$(terraform output -raw cha
t_lambda_function_name)" --since 10m   --filter-pattern '?"Using model" ?"Bedrock response" ?REPORT'
2026-12-14T01:20:06.921000+00:00 2026/12/14/[$LATEST]77b6e80abb6e40d3ad149004a0121dcb Using model: us.amazon.nova-lite-v1:0
2026-12-14T01:20:07.837000+00:00 2026/12/14/[$LATEST]77b6e80abb6e40d3ad149004a0121dcb Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！元気ですよ。あなたはどうですか？何かお話ししたいことや質問があれば、どうぞお気軽に聞いてくださいね！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 4, "outputTokens": 35, "totalTokens": 39, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-14T01:20:07.842000+00:00 2026/12/14/[$LATEST]77b6e80abb6e40d3ad149004a0121dcb REPORT RequestId: 53ec49c9-9e84-4517-a477-0c10d49d3a89  Duration: 2676.73 ms    Billed Duration: 2997 ms        Memory Size: 128 MB        Max Memory Used: 90 MB  Init Duration: 319.90 ms
```

- 気づき・疑問：AWSの無料枠は限りがあるので、AWSのログインが必要なく、ローカルにできる部分は、ログインせずに無料枠を大切にしておきたいと考えた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 
- やったこと：初回デプロイを完了し、動作を確かめる
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：時刻: 2026/12/14T01:20:07.842000+00:00、使ったモデル: us.amazon.nova-lite-v1:0 、トークン数: 、実行時間: 2676.73 ms 、公開範囲: 自分のアカウントのみ 、構成:、
月額試算:
入出力トークン数が　STEP5のusageより"inputTokens": 4, "outputTokens": 35
また、このモデルの料金は、入力：1,000トークンあたり $0.00006、出力：1,000トークンあたり $0.00024
したがって一か月の質問数を20000回と仮定すると、
20000*(4*$0.00006*0.001 + 35*0.00024*0.001) = $0.1728

- AI ツールを使った箇所と、自分で確かめた範囲：全て自分で確かめた

- 気づき・疑問：月額試算は日本円で約27.88円でかなり安価である。このモデルはliteモデルのため安価であると予想した。時間があれば通常モデルや最新モデルとの月額試算の比較を行いたい。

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

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：

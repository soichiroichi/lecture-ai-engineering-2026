# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```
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
- STEP 4 の `cloudfront_distribution_id`："E27CCTJC8BB15L"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```
2026-12-06T04:56:48.754000+00:00 2026/12/06/[$LATEST]3e42d443f16445d8b897fd5c497dd4bb Using model: us.amazon.nova-lite-v1:0
2026-12-06T04:56:50.393000+00:00 2026/12/06/[$LATEST]3e42d443f16445d8b897fd5c497dd4bb Bedrock response: {"output": {"message": {"content": [{"text": "体の左右のバランスや機能に不安がある場合、相談する専門家によって適切なアドバイスや治療を受けることができます。以下の専門家に相談することをおすすめします：\n\n1. **整形外科医**: 体の構造や機能に問題がある場合、整形外科医が適切な診断と治療を提案できます。\n\n2. **理学療法士**: 体のバランスや機能を改善するためのエクササイズやリハビリテーションを提供できます。\n\n3. **整骨院・接骨院**: 筋肉や関節の不調を整えるための施術を提供します。\n\n4. **スポーツ医学専門家**: スポーツや運動に関連する体の不調の改善をサポートできます。\n\n5. **カイロプラクター**: 背骨や体の構造の調整を行う専門家で、体のバランスに影響を与える可能性があります。\n\n6. **神経内科医**: 神経系の問題が体の左右のバランスに影響している可能性がある場合に相談します。\n\nまずは、一般的な医療機関やクリニックで相談することをおすすめします。症状や不安の具体的な内容を伝えることで、適切な専門家への紹介を受けられるでしょう。また、健康保険の適用範囲や予約の方法など、相談する前に確認しておくと良いでしょう。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 515, "outputTokens": 292, "totalTokens": 807, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T04:56:50.395000+00:00 2026/12/06/[$LATEST]3e42d443f16445d8b897fd5c497dd4bb REPORT RequestId: e33194e0-be4f-4561-9118-c6a2204b1b61    Duration: 1645.74 ms    Billed Duration: 1646 ms        Memory Size: 128 MB    Max Memory Used: 92 MB
```

- 気づき・疑問：手順通り問題なく進めたが、講義中でもあったように、コマンド実行中の待ち時間に、画面上に何らかの動きがあるとユーザ側も不安を感じにくいことがわかった。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：
  * デプロイ完了後のAWSコンソールでの状況確認
  * コンソールのCloudWatch Logsでログを確認
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  1. URLが発行され、認証が機能するすることを確認んした。
  2. 質問を送り回答があった。Enterキーをおすと漢字変換の確定を意図してても送信として実行されるので、不便だった。
  3. CloudWatch Logsコンソールを開いて確認できた。
  3. 月額試算: 1.64k USD/month
- AI ツールを使った箇所と、自分で確かめた範囲：
  * 一度github codespaceを終了したため、チャットボットにアクセスできなくなった。AIツールに相談し、npmで再度ビルドしてURLを再表示してアクセスできるようになった。Codespace上（ローカル）に立てたリソースは消えたが、クラウド環境に建てたリソースはそのまま残っていることが確認できた。
  * CloudWatch Logsの機能で用意されたAIツールを用いて、これまでの利用状況を踏まえてひと月あたりのコストを試算するクエリを作成した。
- 気づき・疑問：AWSのマネージメントサービスは多岐にわたっていて、それぞれコンソールでも色々なことが確認できるが、慣れていないとどの画面で何が表示されているのか判別するのが難しい。また、コスト的、セキュリティ的に危険な設定などもあるので、きちんと理解したうえで利用する必要があるが、これも判断が難しいと感じた。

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

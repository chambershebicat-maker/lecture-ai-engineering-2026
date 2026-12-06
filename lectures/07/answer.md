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

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：cloudfront_distribution_id = "E2ASJDLRGHCBWA"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T02:29:30.938000+00:00 2026/12/06/[$LATEST]c1ee70d6e9a0433bbec96f99c354fb39 Using model: us.amazon.nova-lite-v1:0
2026-12-06T02:29:32.003000+00:00 2026/12/06/[$LATEST]c1ee70d6e9a0433bbec96f99c354fb39 Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、私は実時間の情報にアクセスできないため、現在の時間をお伝えすることはできません。お手持ちのデバイス（スマートフォン、時計、コンピューターなど）で時間を確認することをお勧めします。もし他にお手伝いできることがあれば、お気軽に聞いてください。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 5, "outputTokens": 68, "totalTokens": 73, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T02:29:32.020000+00:00 2026/12/06/[$LATEST]c1ee70d6e9a0433bbec96f99c354fb39 REPORT RequestId: ec31931f-01c1-4ff8-a035-cfbb00173800    Duration: 2937.06 ms    Billed Duration: 3318 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 380.88 ms
2026-12-06T02:29:42.831000+00:00 2026/12/06/[$LATEST]c1ee70d6e9a0433bbec96f99c354fb39 Using model: us.amazon.nova-lite-v1:0
2026-12-06T02:29:44.851000+00:00 2026/12/06/[$LATEST]c1ee70d6e9a0433bbec96f99c354fb39 Bedrock response: {"output": {"message": {"content": [{"text": "私は以下のようなことができます：\n\n1. **情報提供**: 多様なトピックに関する情報や知識を提供します。例えば、科学、歴史、技術、文化など。\n\n2. **質問への回答**: 一般的な質問や特定の分野に関する質問に答えることができます。\n\n3. **文章作成**: エッセイ、レポート、物語、詩、マーケティングテキストなど、様々な種類の文章を生成します。\n\n4. **プログラミング支援**: コードの例示、デバッグのヒント、アルゴリズムの説明などを提供します。\n\n5. **学習支援**: 数学、物理、言語学習など、様々な科目の勉強を支援します。\n\n6. **アイデア生成**: アイデア出しや創造的なプロジェクトに役立つ提案を提供します。\n\n7. **翻訳**: 複数の言語間での文章の翻訳が可能です。\n\n8. **対話と会話練習**: 会話の練習や特定の会話シナリオのシミュレーションを行います。\n\n9. **アドバイス提供**: 一般的なアドバイスやガイダンスを提供します（ただし、専門的なアドバイスについては専門家に相談することを推奨します）。\n\n10. **エンターテイメント**: ジョーク、物語、トリビアなど、楽しい情報を提供します。\n\nこれらの機能を組み合わせて、様々なニーズに対応することができます。具体的な質問やリクエストがあれば、お気軽にお知らせください。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 81, "outputTokens": 336, "totalTokens": 417, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T02:29:44.859000+00:00 2026/12/06/[$LATEST]c1ee70d6e9a0433bbec96f99c354fb39 REPORT RequestId: cecd0742-bb2a-4408-8110-f601c7e1a2ed    Duration: 2027.92 ms    Billed Duration: 2028 ms        Memory Size: 128 MB     Max Memory Used: 90 MB
```

- 気づき・疑問：
以前の演習宿題でも言及のあったことではありますが
インプットが前の質問と出力をすべて食って回答してくるため
もう必要のない情報を繰り返し出力してきて非常に厄介でした

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：
10回質問、毎日使用を前提とした記録と試算
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
| 動作 | 
ログで確かめたこと：何ができる？
時刻：2026-12-06T02:29:42.831000+00:00
使ったモデル：us.amazon.nova-lite-v1:0
トークン数："inputTokens": 81, "outputTokens": 336, "totalTokens": 417
実行時間：Duration: 2027.92 ms    Billed Duration: 2028 ms
| 公開範囲 | 画面の URL・API・サインアップを、誰が使えるか。ログインしないと何ができないか |
画面のURL:cloudfront_url = "https://d2eneadi7q22si.cloudfront.net"
使えるユーザ：aws_account_id = "219609272120"
ログインしないと何ができないか：チャットボットの起動ができない、HTTP/2 401のエラーが発生する
| 構成 | 「演習で作るアプリ」の表の役割が、どのリソースにあたるか（`terraform state list` で一覧を表示できます） |
役割	：Terraformリソース
画面の配信（CDN）：	aws_cloudfront_distribution.website
画面ファイルの保存：	aws_s3_bucket.website
利用者の認証：	aws_cognito_user_pool.chatbot、aws_cognito_user_pool_client.chatbot
API の入口：	aws_api_gateway_rest_api.chatbot、aws_api_gateway_stage.prod
アプリの処理：	aws_lambda_function.chat
回答の生成：	Terraform リソースではなく、Lambdaから既存の Bedrock モデル（Nova Lite）を呼び出す
ログ：	aws_cloudwatch_log_group.chat_lambda
| 月額試算 | 
累計48銭
◆us.amazon.nova-lite-v1:0：39銭
・1740.6：10回の質問のインプットトークンの累計の平均値
・389.2：10回の質問のアウトプットトークンの累計の平均値
・us.amazon.nova-lite-v1:0の金額：1000000インプットにつき0.072USD（1インプットにつき0.000000072 USD）、同アウトプットにつき0.288USD（0.000000288 USD）(アジアパシフィック東京の場合)
・一日の使用回数は10回、月に30日仕様を想定、使用者は自分だけなので一人：1*10*30=300
・質問数 ×（入力トークン数 × 入力単価 ＋ 出力トークン数 × 出力単価）で計算します
10*（1740.6*0.000000072 + 389.2*0.000000288）＝0.001120896＋0.001253232＝0.002374128USD
日本円換算（1$160.72円）で0.3803353056円
切り上げで39銭
◆API Gateway　：0円（APIなし）
無料枠	各API月100万回
無料期間	原則、新規利用者の登録から12か月
◆Lambda：0円（関数なし）
無料リクエスト	月100万回
無料実行時間	月400,000 GB秒
◆S3：9銭
85.6 KB使用
85.6 * 1024 * 1024= 0.00008163GB
1GBあたり月額0.023USD
0.023USD*0.00008163GB*160.2(為替＄→￥)＊30（日数分増加の可能性考慮）=0.000300773898円*30=0.0003円*30=0.009円
※S3に無料枠の概念はない
◆CloudWatchLog：0円
IncomingBytes　月間ログ取り込み量：15KB＊30日想定 = 450KB
IncomingLogEvents　ログ出力回数：7回
・無料枠
ログ取り込み・保存・分析	合計5GB/月
5Gは越えない、無料枠を超えてから課金されるため無料枠の範囲内
◆CroudFront：0円
リクエスト：日間５回、月間１５０回
データ転送量：日間239.35KB、月間7,180.5KB（グラフ切り捨てのため微差あり）
・従量課金の無料利用枠
リクエスト	1,000万回/月
データ転送量	1TB/月
使い込んでも無料枠を超えないため０円
- AI ツールを使った箇所と、自分で確かめた範囲：
１：「演習で作るアプリ」の表の役割が、どのリソースにあたるかの質問にAIエージェントを使用
２：us.amazon.nova-lite-v1:0　の月額試算を自力で実施したのち
　　それ以外の月額試算の調査のため、AIエージェントを使用して使用料の確認方法と無料枠について調査してもらい
　　実際の使用量計算は自力で実施

- 気づき・疑問：
一人で使用する前提で、たった6サービス分調べるだけでもとてつもなく時間がかかり
クラウドサービスを業務に取り入れることの大変さに気づかされた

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
バケット simplechat-tfstate-（アカウントID）-us-east-1 を削除しました。

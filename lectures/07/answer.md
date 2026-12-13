# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```# aws_lambda_function.chat will be created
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
- STEP 4 の `cloudfront_distribution_id`："EMH6B7QH23FB1"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```2026-12-13T14:58:55.885000+00:00 2026/12/13/[$LATEST]2ec34b89950e4ae984dbf3df68cc38df Using model: us.amazon.nova-lite-v1:0
2026-12-13T14:58:58.735000+00:00 2026/12/13/[$LATEST]2ec34b89950e4ae984dbf3df68cc38df Bedrock response: {"output": {"message": {"content": [{"text": "日本でみかんの生産地として有名な都道府県は、主に以下の場所が挙げられます：\n\n1. **和歌山県**：和歌山県は、日本で最も有名なみかんの生産地です。特に有田みかんや紀州みかんが有名で、その品質の高さと甘さで知られています。\n\n2. **愛媛県**：愛媛県も有名なみかんの産地で、特に「温州みかん」が有名です。愛媛県産のみかんは、その鮮やかな色と甘さで知られています。\n\n3. **広島県**：広島県もみかんの生産地として有名で、特に「越智みかん」が知られています。広島県産のみかんは、その豊かな風味と多汁さで人気があります。\n\n4. **その他**：宮崎県、熊本県、長崎県などもみかんの生産地として知られていますが、上記の3つが特に有名です。\n\nこれらの県では、みかん農家が丁寧に手作業で摘み取ることが多いため、みかんは高品質で有名です。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 19, "outputTokens": 278, "totalTokens": 297, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-13T14:58:58.746000+00:00 2026/12/13/[$LATEST]2ec34b89950e4ae984dbf3df68cc38df REPORT RequestId: 97ef40af-2f25-4a81-88cb-bb8dee2ce84f Duration: 4618.80 ms    Billed Duration: 4960 ms        Memory Size: 128 MB     Max Memory Used: 90 MB       Init Duration: 340.75 ms
2026-12-13T14:59:47.687000+00:00 2026/12/13/[$LATEST]2ec34b89950e4ae984dbf3df68cc38df Using model: us.amazon.nova-lite-v1:0
2026-12-13T14:59:49.498000+00:00 2026/12/13/[$LATEST]2ec34b89950e4ae984dbf3df68cc38df Bedrock response: {"output": {"message": {"content": [{"text": "佐賀県は確かに、みかんの生産地として歴史的に知られています。\n\n戦前からみかんの栽培が盛んで、昭和40年代頃までは、全国有数の生産地として知られていました。\n\nしかし、その後の農業構造改革や生産コストの増加、労働力不足などの要因により、みかんの生産量は徐々に減少しています。\n\n現在では、和歌山県や愛媛県などの他の県に生産量で追い抜かれていますが、佐賀県でもみかんの栽培は続いており、特に「佐賀のからつみかん」は、その甘さとジューシーさで人気があります。\n\n都道府県の生産量は、時代の流れや農業政策の変化などにより変動しますが、佐賀県はみかんの生産地としての誇りと伝統を持ち続けています。\n\n生産地の変動は、農業技術の進歩や気候条件の変化など、様々な要因によって影響を受けるため、常に変化しています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 334, "outputTokens": 234, "totalTokens": 568, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-13T14:59:49.504000+00:00 2026/12/13/[$LATEST]2ec34b89950e4ae984dbf3df68cc38df REPORT RequestId: d7000d01-5e82-49f8-91a6-bbbca0d6225b Duration: 1813.91 ms    Billed Duration: 1814 ms        Memory Size: 128 MB     Max Memory Used: 90 MB
2026-12-13T15:00:41.724000+00:00 2026/12/13/[$LATEST]2ec34b89950e4ae984dbf3df68cc38df Using model: us.amazon.nova-lite-v1:0
2026-12-13T15:00:43.022000+00:00 2026/12/13/[$LATEST]2ec34b89950e4ae984dbf3df68cc38df Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、現在のシステムでは、リアルタイムのデータにアクセスしてグラフを表示することができません。\n\nしかし、日本農林規格協会や農林水産省の統計データをもとに、過去の都道府県別みかんの生産量の推移を概説します。\n\n和歌山県、愛媛県、広島県などの県が有名で、これらは長期にわたって生産量が安定しています。\n\n佐賀県などは生産量が減少していますが、それでも重要な生産地であることに変わりはありません。\n\n各都道府県の農業統計や過去の報告書を参照することで、より詳細な生産量の推移を確認できます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 599, "outputTokens": 155, "totalTokens": 754, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-13T15:00:43.025000+00:00 2026/12/13/[$LATEST]2ec34b89950e4ae984dbf3df68cc38df REPORT RequestId: fd352f58-86e2-47e1-9ed1-e34ff8ade9b6 Duration: 1305.47 ms    Billed Duration: 1306 ms        Memory Size: 128 MB     Max Memory Used: 90 MB
2026-12-13T15:01:42.725000+00:00 2026/12/13/[$LATEST]2ec34b89950e4ae984dbf3df68cc38df Using model: us.amazon.nova-lite-v1:0
2026-12-13T15:01:44.869000+00:00 2026/12/13/[$LATEST]2ec34b89950e4ae984dbf3df68cc38df Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、現在のシステムでは、リアルタイムのデータにアクセスしてグラフを表示することができません。\n\nしかし、過去の報告書や統計データをもとに、1980年から10年ごとに2020年までの上位5都道府県の生産量を概説します。\n\n*   **1980年**\n\n    1.  和歌山県\n    2.  愛媛県\n    3.  広島県\n    4.  佐賀県\n    5.  熊本県\n\n*   **1990年**\n\n    1.  和歌山県\n    2.  愛媛県\n    3.  広島県\n    4.  熊本県\n    5.  宮崎県\n\n*   **2000年**\n\n    1.  和歌山県\n    2.  愛媛県\n    3.  広島県\n    4.  宮崎県\n    5.  佐賀県\n\n*   **2010年**\n\n    1.  和歌山県\n    2.  愛媛県\n    3.  広島県\n    4.  熊本県\n    5.  宮崎県\n\n*   **2020年**\n\n    1.  和歌山県\n    2.  愛媛県\n    3.  広島県\n    4.  熊本県\n    5.  宮崎県\n\nこれらのデータは、あくまでも概略であり、正確な生産量は農業統計や各都道府県の報告書を参照してください。\n\nまた、生産量の変動は、気候条件、農業技術の進歩、労働力の変化など、様々な要因に影響されます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 789, "outputTokens": 392, "totalTokens": 1181, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-13T15:01:44.886000+00:00 2026/12/13/[$LATEST]2ec34b89950e4ae984dbf3df68cc38df REPORT RequestId: 9ccd475d-d110-4928-a7e0-8615544cbfbe Duration: 2171.02 ms    Billed Duration: 2172 ms        Memory Size: 128 MB     Max Memory Used: 90 MB

```

- 気づき・疑問：LLMとして動作するGUIを作成することができた。折れ線グラフの作成を依頼したが、それは実行できないとのことであった。モデルのできること、できないことの線引きがわからなかった。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：実行先確認、環境を揃える、planを読む、初回デプロイ、URL認証、質問と回答で挙動確認、ログ確認、月額試算
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：公開範囲は自分のみ。月額試算は入力単価$0.06/100万トークン、出力単価$0.24/100万トークンと仮定し、入力が800トークン/回、出力が400トークン/回、月使用回数を3000回/月とすると、月額$0.432となる。
- AI ツールを使った箇所と、自分で確かめた範囲：みかんの生産地について尋ねた。月額試算は講義資料を基に今回のトークン数で試算した。
- 気づき・疑問：LLMとして動作するGUIを作成することができた。折れ線グラフの作成を依頼したが、それは実行できないとのことであった。モデルのできること、できないことの線引きがわからなかった。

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-xxxxxx-us-east-1 を削除しました。

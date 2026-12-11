# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：  Plan: 36 to add, 0 to change, 0 to destroy.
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

- STEP 4 の apply の最後の行： Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E35F3V7J9SSX41
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-11T17:56:36.828000+00:00 2026/12/11/[$LATEST]da6579fc6ece4dc4910aa80f838e9cde Using model: us.amazon.nova-lite-v1:0
2026-12-11T17:56:39.124000+00:00 2026/12/11/[$LATEST]da6579fc6ece4dc4910aa80f838e9cde Bedrock response: {"output": {"message": {"content": [{"text": "あなたが現在取り組んでいるプロジェクトや状況に応じて、次に何をすべきかは異なります。しかし、一般的には以下のようなステップを試みることができます：\n\n1. **目標を再確認する**:\n   - 何を達成したいのか、具体的な目標は何かを明確にします。\n\n2. **計画を立てる**:\n   - 目標を達成するための具体的なステップを書き出します。\n   - 優先順位をつけ、一つずつ取り組んでいくようにします。\n\n3. **必要な情報やリソースを集める**:\n   - 目標達成に必要な情報やリソースが何かをリストアップします。\n   - 必要な情報やツールがない場合は、調べるか調達します。\n\n4. **行動に移す**:\n   - 計画に基づいて、一つずつ行動を起こしていきます。\n   - 途中で困難に直面しても、柔軟に対応できるようにします。\n\n5. **進捗を確認する**:\n   - 定期的に進捗を確認し、目標に近づいているかをチェックします。\n   - 必要に応じて計画を修正します。\n\n6. **フィードバックを得る**:\n   - 他の人からのフィードバックを求めることで、新たな視点を得ることができます。\n   - 自分では気づかなかった問題点や改善点を見つけることができます。\n\n具体的な状況やプロジェクトがわかれば、より詳細なアドバイスができるかもしれません。何か特別に取り組んでいるプロジェクトや目標があれば、教えてください。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 11, "outputTokens": 347, "totalTokens": 358, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-11T17:56:39.128000+00:00 2026/12/11/[$LATEST]da6579fc6ece4dc4910aa80f838e9cde REPORT RequestId: 36bd5ce2-e524-4d7d-bd62-d3e2322e8222 Duration: 4242.89 ms    Billed Duration: 4642 ms        Memory Size: 128 MB     Max Memory Used: 90 MB       Init Duration: 398.55 ms
```

- 気づき・疑問：　今のままの状態では、自分が用意したいサービスに対して、自身で適切なコンポーネントを選択することができない、ということがわかった。全体像がわかっていてこそその時々で適切なコンポーネントが選べることを痛感した。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎

- やったこと：初回デプロイを完了・確認すること。　　
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
動作　→　作成したURLからログインし、入力待ち画面から質問を投げ、Bedrockから回答が得られることを確認した。時刻は　2026-12-11T17:56:36.828000+00:00　使ったモデルは us.amazon.nova-lite-v1:0　トークン数は358トークン、実行時間は、4242.89 ms　
公開範囲　→　ログイン画面はURLを知る者は誰でも見えるが、ログインできるのは　Terraform の `allowed_emails` に登録された自分のアドレスのみ。
構成　→　ログイン画面配信に　CloudFront、S3、認証に　Cognito、　APIに　API Gateway、処理に　Lambda、回答生成にBedrock、実行ログは　CloudWatch Logs　
月額試算　→　利用者100人　×　質問10個／日　×　20日と仮定。一つの質問につき入力11トークン、出力347トークン、Amazon Bedrock のオンデマンド料金を入力 $0.060/百万トークン、出力 $0.240/百万トークンとすると、推論費用の月額試算は　20,000 × (11 × $0.060/1,000,000 + 347 × $0.240/1,000,000) = 約 $1.68/月。無料利用枠や値下がり等は考慮していない。また、他のコンポーネントの料金も考慮していない。 

- AI ツールを使った箇所と、自分で確かめた範囲：上記「構成」と「月額試算」に記述すべき内容はCopilotに尋ねて参考にした。内容については自分で検索して可能な限り確かめた。

- 気づき・疑問：実際に手を動かしてやってみて、やっと少し手順を理解できたように思う。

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-xxxxxxxxxxxx-us-east-1 を削除しました。

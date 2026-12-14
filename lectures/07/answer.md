# 第7回 解答

## 演習

- STEP 3 の plan の最後の行：
  Plan: 36 to add, 0 to change, 0 to destroy.

- STEP 3 の plan のうち、aws_lambda_function.chat のブロック：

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
              + "MODEL_ID" = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)
      + logging_config (known after apply)
      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：
  Apply complete! Resources: 36 added, 0 changed, 0 destroyed.

- STEP 4 の cloudfront_distribution_id：
  E2ECLSVJBG85L6

- STEP 5 のログイン前の API の結果：
  HTTP/2 401

- STEP 5 の Lambda のログ：

```text
2026-12-05T12:28:28.258000+00:00 2026/12/05/[$LATEST]502588c8bbce4f9bb3e0537451c5a6e5 Using model: us.amazon.nova-lite-v1:0
2026-12-05T12:28:29.405000+00:00 2026/12/05/[$LATEST]502588c8bbce4f9bb3e0537451c5a6e5 Bedrock response: {"output": {"message": {"content": [{"text": "人工知能（AI）は、コンピューターシステムが人間のような知的プロセスを実行できるようにする技術です。機械学習、自然言語処理、画像認識などの分野を含み、データ分析を通じて自動的に学習し、適応する能力を提供します。AIはさまざまな産業で応用され、効率性と生産性を向上させています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 15, "outputTokens": 86, "totalTokens": 101, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T12:28:29.420000+00:00 2026/12/05/[$LATEST]502588c8bbce4f9bb3e0537451c5a6e5 REPORT RequestId: 56ecc429-a807-4cc1-ac72-610b050e49bf Duration: 2970.07 ms Billed Duration: 3321 ms Memory Size: 128 MB Max Memory Used: 90 MB Init Duration: 350.23 ms
```

- 気づき・疑問：
  Terraformを使用することで、複数のAWSサービスを一括して構築できることが分かった。また、planで事前に変更内容を確認することが、意図しないリソースの変更や削除を防ぐ上で重要だと感じた。

## 宿題

- どこまで進んだか：基礎

- やったこと：
  講座専用AWS環境にチャットアプリをデプロイし、ログイン、AIの回答生成、未認証APIアクセスの拒否、Lambdaの実行ログを確認した。

- 基礎の記録（動作・公開範囲・構成・月額試算）：

### 動作

2026年12月5日21時28分に、日本語で質問し、Amazon Nova Liteから正常に回答が返ることを確認した。

- 入力トークン数：15
- 出力トークン数：86
- 合計トークン数：101
- Lambda実行時間：2970.07 ms
- 課金対象実行時間：3321 ms
- 設定メモリ：128 MB
- 最大メモリ使用量：90 MB

### 公開範囲

CloudFrontのURLからログイン画面にアクセスできる。チャット機能の利用にはCognitoによる認証が必要であり、配布構成では事前登録された利用者のみログイン可能である。

認証なしでAPIにアクセスしたところ、HTTP 401が返ることを確認した。

### 構成

| 役割 | AWSサービス |
|---|---|
| 画面配信 | CloudFront |
| 画面ファイルの保存 | S3 |
| 利用者認証 | Cognito |
| APIの入口 | API Gateway |
| アプリケーション処理 | Lambda |
| AI推論 | Amazon Bedrock（Nova Lite） |
| ログ管理 | CloudWatch Logs |
| Terraform stateの保存 | S3 |

### 月額試算

利用者100人、1人1日10回、月20日利用すると仮定した。

月間質問数：100 × 10 × 20 = 20,000回

Amazon Nova Liteの単価（100万トークンあたり）：

- 入力：0.06 USD
- 出力：0.24 USD

実測値に基づく推論費用：

- 入力：20,000 × 15 × 0.06 / 1,000,000 = 0.018 USD
- 出力：20,000 × 86 × 0.24 / 1,000,000 = 0.4128 USD
- 合計：0.4308 USD/月

無料利用枠適用前の推論費用であり、Lambda、API Gateway、S3、CloudFront、CloudWatch Logs等の費用は別途必要となる。

また、会話履歴や回答の長さによって実際の費用は変動する。

参考：
- 第7回講義資料 p.95、97
- https://aws.amazon.com/bedrock/pricing/

- AIツールを使った箇所と、自分で確かめた範囲：
  ChatGPTを使用して、操作手順、コマンド、エラーへの対処、ログの整理、費用試算、解答作成の支援を受けた。AWS認証、Terraformの実行、アプリへのログイン、質問の送信、未認証APIへのアクセス、ログ取得は自分で実施した。

- 気づき・疑問：
  現在、医療分野でのAI活用やRAGシステムの開発に取り組んでいる。今回の演習を通じて、AIモデルの性能だけでなく、認証、アクセス制御、ログ管理、コスト管理を含めたシステム全体の設計が重要であると感じた。

### 実装 の記録

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果：

### 発展2 の記録

- 2-1 判断の基準：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行：
- 2-1 カナリアの結果：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

- 片付けの状況：実施済み（2026年12月5日）
- terraform destroy の最後の行：Apply complete! Resources: 0 added, 0 changed, 36 destroyed.
- state 用のバケットの削除：完了（9件のバージョンおよびバケット本体を削除）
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
      + source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }

```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`："E3VKHS8PB5AXRU"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```--filter-pattern '?"Using model" ?"Bedrock response" ?REPORT'
2026-11-30T11:59:38.064000+00:00 2026/11/30/[$LATEST]80ecf70ae07e4f5fa4e9ad71f85eecb7 Using model: us.amazon.nova-lite-v1:0
2026-11-30T11:59:39.085000+00:00 2026/11/30/[$LATEST]80ecf70ae07e4f5fa4e9ad71f85eecb7 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできますか？何か質問や話したいことがありますか？日本のこと、技術、文化、その他いろいろなトピックについて話すことができますよ。どうぞお気軽にどうぞ！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 52, "totalTokens": 54, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-11-30T11:59:39.103000+00:00 2026/11/30/[$LATEST]80ecf70ae07e4f5fa4e9ad71f85eecb7 REPORT RequestId: 5ac8a15c-ec55-4a90-810b-4ec07d0e8f5f   Duration: 2796.64 ms    Billed Duration: 3146 ms       Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 348.78 ms

```

- 気づき・疑問：おまじないを貼り付け続けるだけで本質的な理解には至れていないが、ひとまずすべて動作した。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

■動作について
- PCのほか、スマホにURLを送信し、スマホのブラウザでログイン・動作することを確認した。

■公開範囲について
- URLさえ把握していれば誰でもWEBアプリにはたどり着けるが、メールやパスワードを誤るとサインインが失敗した。

■構成について（「演習で作るアプリ」の表の役割が、どのリソースにあたるか）

| 役割 | AWS のサービス | リソース |
|---|---|---|
| 画面の配信（CDN） | Amazon CloudFront | `aws_cloudfront'を含むリソース |
| 画面ファイルの保存 | Amazon S3 | `aws_s3`を含むリソース |
| 利用者の認証 | Amazon Cognito | `aws_cognito`を含むリソース |
| API の入口 | Amazon API Gateway | `aws_api_gateway`を含むリソース |
| アプリの処理 | AWS Lambda（Python） | `lambda`を含むリソース |
| 回答の生成 | Amazon Bedrock（Amazon Nova Lite） | `lambda_bedrock`を含むリソースを介してモデルを呼び出している |
| ログ | Amazon CloudWatch Logs | `saws_cloudwatch_log`を含むリソース |

■月額試算　
利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回と仮定。
1 回あたりの入力・出力のトークン数は、各々約1,000と仮定。
使ったモデル（terraform output model_id="us.amazon.nova-lite-v1:0"）の入力・出力の単価は、100万（1M）トークンあたり入力 $0.06、出力 $0.24
推論の月額 = 質問数 20,000 回 ×（入力トークン数 1,000回 × 入力単価 $0.00000006 ＋ 出力トークン数 1,000 回 × 出力単価 $0.00000024）=$6
日本円で約1,000円前後と見積もられる。
- AI ツールを使った箇所と、自分で確かめた範囲：Quriに宿題の「構成」の意味がわからなかったので問うた。terraform state listで一覧は確認した。
- 気づき・疑問：sync forkするたび天下り式に設計がやってくるのでなかなか理解が追いつかなかったが、どうやら天下り式に降ってきたリポジトリの中身がaws認証を介して具現化されたと理解した。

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

- 片付けの状況：済）
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：state バケット : simplechat-tfstate-506207915321-us-east-1state

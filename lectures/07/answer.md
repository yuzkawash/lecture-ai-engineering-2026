# 第7回 解答

## 演習

STEP 3 の plan の最後の行：

```text
Plan: 36 to add, 0 to change, 0 to destroy.
```

STEP 3 の plan のうち、\aws_lambda_function.chat\ のブロック（# aws_lambda_function.chat will be created\ の行から、対応する }\ まで）：

```text
※ plan ファイルが残っていなかったため、terraform state show aws_lambda_function.chat の結果から主要設定を記載した。

# aws_lambda_function.chat will be created

resource "aws_lambda_function" "chat" {
  architectures = [
    "x86_64",
  ]

  function_name = "simplechat-chat"
  handler       = "index.lambda_handler"
  memory_size   = 128
  package_type  = "Zip"
  publish       = false
  runtime       = "python3.14"
  timeout       = 30

  tags_all = {
    "Environment" = "Dev"
    "ManagedBy"   = "Terraform"
    "Project"     = "simplechat"
  }

  environment {
    variables = {
      "MODEL_ID" = "us.amazon.nova-lite-v1:0"
      "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
    }
  }

  ephemeral_storage {
    size = 512
  }

  logging_config {
    log_format = "Text"
    log_group  = "/aws/lambda/simplechat-chat"
  }

  tracing_config {
    mode = "PassThrough"
  }
}
```

STEP 4 の apply の最後の行：

```text
Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
```

STEP 4 の \cloudfront_distribution_id\：

```text
EFSGNWPXAYHSZ
```

STEP 5 のログイン前の API の結果（\curl\ の 1 行目）：

```text
HTTP/2 401
```

STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
Using model: us.amazon.nova-lite-v1:0

Bedrock response:
inputTokens: 48
outputTokens: 289
totalTokens: 337

REPORT
Duration: 1709.51 ms
Memory Size: 128 MB
Max Memory Used: 90 MB
```

気づき・疑問：

```text
Terraform により CloudFront、API Gateway、Lambda、Cognito、S3 などの AWS リソースが一括で構築されることを確認した。

また、ログイン前に API を直接呼び出した場合には HTTP 401 Unauthorized が返され、Cognito による認証が有効に機能していることを確認した。
```

## 宿題

どこまで進んだか：

```text
基礎
```

やったこと：

```text
AWS SSO を利用して AWS 環境へログインし、Terraform を用いてチャットアプリをデプロイした。

CloudFront 経由で画面へアクセスし、ログイン後にチャットの応答を確認した。

また、認証なしで API にアクセスした場合に HTTP 401 が返ることを確認した。

CloudWatch Logs を用いて Lambda の実行ログも確認した。
```

基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

### 動作

```text
CloudFront 経由でアプリにアクセスし、ログイン後に質問を送信したところ正常に回答が返された。

使用モデル：
us.amazon.nova-lite-v1:0

ログから確認した情報：
inputTokens: 48
outputTokens: 289
totalTokens: 337

実行時間：
Duration: 1709.51 ms

メモリ使用量：
Memory Size: 128 MB
Max Memory Used: 90 MB
```

### 公開範囲

```text
アプリの画面は CloudFront 経由で公開されている。

ただし、terraform.tfvars の allowed_emails に登録したメールアドレスのみログイン可能であり、サインアップ機能は無効化されている。

認証なしで API を呼び出したところ HTTP/2 401 Unauthorized が返され、未認証ユーザーは利用できないことを確認した。
```

### 構成

```text
画面配信：
CloudFront（aws_cloudfront_distribution.website）

静的コンテンツ保管：
S3（aws_s3_bucket.website）

認証：
Cognito User Pool（aws_cognito_user_pool.chatbot）
Cognito User Pool Client（aws_cognito_user_pool_client.chatbot）

API：
API Gateway（aws_api_gateway_rest_api.chatbot）

アプリケーション処理：
Lambda（aws_lambda_function.chat）

ログ出力：
CloudWatch Logs（aws_cloudwatch_log_group.chat_lambda）

生成 AI：
Amazon Bedrock（Amazon Nova Lite）
```

### 月額試算

```text
前提

利用者数：100人
利用回数：1人あたり10回／日
利用日数：20営業日／月

月間質問数

100 × 10 × 20
＝20,000回

実測

入力トークン数：48
出力トークン数：289

合計：337トークン／回

月間総トークン数

337 × 20,000
＝6,740,000トークン／月

今回利用したモデルは us.amazon.nova-lite-v1:0 である。

入力トークン数は月間約96万トークン、出力トークン数は月間約578万トークンとなる。

Amazon Bedrock の Nova Lite の料金体系を基に試算すると、推論コストは月額約250円程度と見積もられる。

ただし、このほかに Lambda、API Gateway、CloudFront、CloudWatch Logs、S3 等の利用料金が発生する。
```

AI ツールを使った箇所と、自分で確かめた範囲：

```text
AI ツールには演習手順の確認、Terraform の出力内容の解釈、answer.md の整理を支援してもらった。

AWS SSO の設定、Terraform の実行、アプリのデプロイ、CloudFront へのアクセス、ログイン、API の 401 応答確認、CloudWatch Logs の確認は自分で実施した。
```

気づき・疑問：

```text
これまで API 単体で生成 AI を利用する機会はあったが、今回の演習を通じて CloudFront、Cognito、API Gateway、Lambda、Bedrock を組み合わせることで、認証付きの生成 AI サービスをクラウド上に構築できることを理解できた。

また、Terraform を利用することで多数の AWS リソースをコードで管理できることを体験できた。
```

### 実装 の記録

変更したところと理由：

```text
未実施
```

plan の差分（最後の行と、変わるリソース）：

```text
未実施
```

変更の前後の結果（同じ質問での違い）：

```text
未実施
```

戻し方と、戻した結果：

```text
未実施
```

### 発展1 の記録

接続先と、使ったモデル：

```text
未実施
```

API の仕様（認証・リクエストとレスポンスの形）：

```text
未実施
```

API キーの渡し方：

```text
未実施
```

観測した失敗と、その原因・修正の根拠：

```text
未実施
```

動作の結果（Lambda のログなど）：

```text
未実施
```

元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの Using model:）：

```text
未実施
```

### 発展2 の記録

2-1 判断の基準（Green を出す前に決めたもの）：

```text
未実施
```

2-1 Green の変更：

```text
未実施
```

2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：

```text
未実施
```

2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：

```text
未実施
```

2-1 切り替えたか、切り戻したか、その理由：

```text
未実施
```

2-1 切り戻しにかかった時間：

```text
未実施
```

2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：

```text
未実施
```

2-2 使った AI と、指示（貼り付け）：

```text
未実施
```

2-2 ① デプロイの報告と、自分の判断：

```text
未実施
```

2-2 ② カナリアの状況の報告と、自分の判断：

```text
未実施
```

2-2 ③ 切り替えの報告と、自分の判断：

```text
未実施
```

2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

```text
未実施
```

## 片付け

片付けの状況：

```text
後で行う（予定の時期：第7回課題提出後）
```

terraform destroy の最後の行：

```text
未実施
```

state 用のバケットの削除（delete-state-bucket.sh の最後の行。バケット名に含まれるアカウント ID は伏せます）：

```text
未実施
```
# AWS Lambdaの基本

## 目次
- [AWS Lambdaの基本](#aws-lambdaの基本)
  - [目次](#目次)
  - [AWS Lambdaの基本的な関数](#aws-lambdaの基本的な関数)
  - [AWS Lambdaに環境変数を読み込む](#aws-lambdaに環境変数を読み込む)
    - [補足情報](#補足情報)
  - [AWS Lambda 制限とコールドスタート、ウォームスタート](#aws-lambda-制限とコールドスタートウォームスタート)
- [Amazon DynammoDB と AWS Lambda の連携について](#amazon-dynammodb-と-aws-lambda-の連携について)

**無料枠について**

> Lambda は、イベント通知、もしくはテストを含むコンソールからの呼び出しに応じ処理を起動するたびに、そのリクエストをカウントします。課金は、全関数の合計リクエスト数に応じて行われます。また料金は関数に割り当てたメモリ量により異なります。Lambda には、リクエスト数で 1 か月に 1,000,000 件、コンピューティング時間では毎秒 400,000 GB の無料利用枠があります。

**MEMO**
1. CloudWatchでLambda関数のログを確認することができる
2. 関数の中身を更新するとログのグループが別で作成される

**AWS Lambdaのハードウェアリソース設定**

- メモリ
- エフェメラルストレージ
- タイムアウト時間
  - `設定`タブの`基本設定`セクションで設定可能
- 環境変数
- **IAMロール(実行ロール)**
  - Lambda関数でAWSリソースにアクセスするための権限を定義する。割当られたロールに応じて、S3やDynamoDBなど他のAWSサービスにアクセスできるようになる


## AWS Lambdaの基本的な関数

```javascript
export const handler = async (event, context) => {
  // TODO implement
  const response = {
    statusCode: 200,
    body: JSON.stringify("hi from Lambda! Function on VSCode"),
  };
/**
* eventに関しては、実行時にパラメーターを渡すことができる。
*/
  console.log(`event: ${JSON.stringify(event)}`);
/**
* contextに関しては、AWS側の予約語にアクセスすることができる。
*/
  console.log(`context: ${context.functionName}`);

  return response;
};

```

---

- AWS Lambda デベロッパーガイド
  - https://docs.aws.amazon.com/lambda/   
- `CONTEXT` 解説: 
  - https://docs.aws.amazon.com/ja_jp/lambda/latest/dg/nodejs-context.html

---
## AWS Lambdaに環境変数を読み込む

- `設定`タブの`環境変数`セクションで設定可能
- `process.env.環境変数名`でアクセス可能

```javascript
export const handler = async (event, context) => {
  // TODO implement
  const response = {
    statusCode: 200,
    body: JSON.stringify("hi from Lambda! Function on VSCode"),
  };  
  console.log(`環境変数TEST_ENV_VAR: ${process.env.TEST_ENV_VAR}`);
  return response;
};
```

### 補足情報

- AWS SAM CLI を活用するとローカルでLambda関数の実行やデバッグが可能
  - https://docs.aws.amazon.com/ja_jp/serverless-application-model/latest/developerguide/what-is-sam.html


## AWS Lambda 制限とコールドスタート、ウォームスタート

- 最大実行時間: 15分
- 同時実行数: 1000
- コールドスタート考慮すること
  - Lambda関数が初めて呼び出されたとき、または一定時間呼び出されなかった場合に発生
  - 新しい実行環境がセットアップされるため、初回の呼び出しに遅延が発生することがある
- ウォームスタートになる条件
  - Lambda関数が頻繁に呼び出される場合、既存の実行環境が再利用されるため、コールドスタートの遅延が発生しない


# Amazon DynammoDB と AWS Lambda の連携について

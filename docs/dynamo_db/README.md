# Amazon DynamoDB の基本

## 目次
- [Amazon DynamoDB の基本](#amazon-dynamodb-の基本)
  - [目次](#目次)
  - [AWS Lambda と DynamoDB の連携](#aws-lambda-と-dynamodb-の連携)
    - [CRUD関数を作成し、DynamoDBにデータを追加、削除、更新、取得する](#crud関数を作成しdynamodbにデータを追加削除更新取得する)
      - [Tableの作成](#tableの作成)

---
> AWS 無料利用枠では、25GBのストレージと月間2億回までの読み取り/書き込みリクエストを無料で利用可能

- フルマネージド型 NoSQL データベースサービス
- 高速で低レイテンシ
  - オンデマンドモード: リクエストに応じて、自動的にスケールする
  - プロビジョンドモード: 読み込み/書き込みキャパシティーユニットを指定してスループットを管理する
- https://aws.amazon.com/jp/dynamodb/

## AWS Lambda と DynamoDB の連携

- **AWS LambdaにDynamoDBのIAMロールを付与する**

### CRUD関数を作成し、DynamoDBにデータを追加、削除、更新、取得する

- [AWS SDK for JavaScript](https://docs.aws.amazon.com/ja_jp/sdk-for-javascript/v3/developer-guide/javascript_dynamodb_code_examples.html)

#### Tableの作成

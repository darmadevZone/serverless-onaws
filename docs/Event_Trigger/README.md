# AWS Lambda Event Triggerについて

- [AWS Lambda Event Triggerについて](#aws-lambda-event-triggerについて)
  - [AWS Lambda Triggerについて](#aws-lambda-triggerについて)
  - [Amazon EventBridgeについて](#amazon-eventbridgeについて)
    - [EventBridgeの設定について](#eventbridgeの設定について)
  - [Amazon S3 (Simple Storage Service)](#amazon-s3-simple-storage-service)
  - [まとめ](#まとめ)

---

- [ ] AWS Lambdaにおけるトリガーと、Amazon EventBridge
- [ ] Amazon EventBridge を使ってLambda関数を定期的に起動する ①
- [ ] Amazon EventBridge を使ってLambda関数を定期的に起動する ②
- [ ] Amazon S3の基本
- [ ] S3バケットに`.csv`ファイルが置かれたことをトリガーにLambda関数でバッチ処理をする ①
- [ ] S3バケットに`.csv`ファイルが置かれたことをトリガーにLambda関数でバッチ処理をする ②


## AWS Lambda Triggerについて

- AWS LambdaのトリガーとなるAWSサービスは多数ある
- サービスによって呼び出され方が異なる

1. APIバックエンドのリアルタイム処理(同期)
   - アプリケーション側からトリガーされ、すぐに実行する
2. バッチ処理、バッググラウンド処理(非同期)
   - トリガーを受け付ける。その後非同期で、処理がスタートする

- [AWS Lambdaのトリガーについて](https://docs.aws.amazon.com/ja_jp/lambda/latest/dg/lambda-services.html)

## Amazon EventBridgeについて

AWSサービスや、外部アプリ・SaaSからのイベントを受信し、事前に定義した、ルールに基づいて、適切に宛先にイベントをルーティングする。**サーバーレスイベントバス**サービス

- イベント駆動アーキテクチャの中心を担う
- Schedule機能を利用して、時刻ごとにイベントを発火させることができる。(AM.6:00とか)


### EventBridgeの設定について

- https://docs.aws.amazon.com/ja_jp/eventbridge/latest/userguide/eb-scheduled-rule-pattern.html#eb-cron-expressions


## Amazon S3 (Simple Storage Service)

- ストレージ料金
  - 0.025 USD/GB・月(1ヶ月、1GBファイルあたり3.75円, `150円換算`)
- ユーザーポリシー、バケットポリシーなどのアクセス管理
  - IAMで利用できるユーザーを制限
  - バケット単位でユーザーや、IPアドレスで制限
- Webサイトホスティング機能
  - 静的なサイトであれば、Amazon S3で可能

**ユースケース**
- バックアップ、アーカイブ
- 画像ファイル
- ログのエクスポート先(`S3`)
  - 外部システムがS3にアップロードを行い、S3をトリガーにAWS上の別サービスと連携する

**実例を踏まえた例**
- [ ] S3バケットに`.csv`ファイルが置かれたらトリガー、Lambda関数で`.csv`を読み込みDynamoDBを更新する
- [ ] 

---

**資料**
- https://docs.aws.amazon.com/ja_jp/lambda/latest/dg/with-s3-example.html
- [S3 integrate with Nodejs](https://docs.aws.amazon.com/ja_jp/sdk-for-javascript/v2/developer-guide/s3-example-creating-buckets.html)
- https://docs.aws.amazon.com/ja_jp/sdk-for-javascript/v3/developer-guide/javascript_s3_code_examples.html

```javascript
import {
  paginateListBuckets,
  S3Client,
  S3ServiceException,
} from "@aws-sdk/client-s3";

/**
 * List the S3 buckets in your configured AWS account.
 */
export const helloS3 = async () => {
  // When no region or credentials are provided, the SDK will use the
  // region and credentials from the local AWS config.
  const client = new S3Client({});

  try {
    /**
     * @type { import("@aws-sdk/client-s3").Bucket[] }
     */
    const buckets = [];

    for await (const page of paginateListBuckets({ client }, {})) {
      buckets.push(...page.Buckets);
    }
    console.log("Buckets: ");
    console.log(buckets.map((bucket) => bucket.Name).join("\n"));
    return buckets;
  } catch (caught) {
    // ListBuckets does not throw any modeled errors. Any error caught
    // here will be something generic like `AccessDenied`.
    if (caught instanceof S3ServiceException) {
      console.error(`${caught.name}: ${caught.message}`);
    } else {
      // Something besides S3 failed.
      throw caught;
    }
  }
};
```

## まとめ

1. AWS EventBridgeを用いて、時刻指定で、Lambdaを実行する
2. AWS Lambda, S3を用いて、S3にアップロードをトリガーに、ファイル情報を取得する。

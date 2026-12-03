テナントのバッチジョブ(インポート、エクスポート、ページ移行など)を新しい順に返します。

## パラメータ

| 名前 | 型 | 場所 | 必須 | 説明 |
|------|------|----------|----------|-------------|
| tenantId | string | query | はい |  |
| type | string | query | いいえ | このタイプのジョブのみ。例: migrate-pages。 |
| status | string | query | いいえ | このステータスのジョブのみ: requested、running、success、failed。 |
| skip | integer | query | いいえ | ページングのためにスキップするジョブ数。 |

## レスポンス

戻り値: [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetBatchJobsAPIResponse.php)

## 例

[inline-code-attrs-start title = 'getBatchJobs の例'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// APIキー認証の設定: api_key
$config = FastComments\Client\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// 必要に応じて、以下のコメントを解除してAPIキーのプレフィックス(例: Bearer)を設定してください
// $config = FastComments\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new FastComments\Client\Api\DefaultApi(
    // カスタムHTTPクライアントを使用したい場合は、`GuzzleHttp\ClientInterface`を実装したクライアントを渡してください。
    // これはオプションで、デフォルトでは`GuzzleHttp\Client`が使用されます。
    new GuzzleHttp\Client(),
    $config
);

$tenant_id = 'tenant_id_example'; // string
$options = [
    'type' => 'type_example', // string | このタイプのジョブのみ。例: migrate-pages。
    'status' => 'status_example', // string | このステータスのジョブのみ: requested、running、success、failed。
    'skip' => 56, // int | ページングのためにスキップするジョブ数。
];


try {
    $result = $apiInstance->getBatchJobs($tenant_id, $options);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->getBatchJobs: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]
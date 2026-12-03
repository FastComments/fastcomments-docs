## パラメータ

| 名前 | 型 | 場所 | 必須 | 説明 |
|------|------|----------|----------|-------------|
| tenantId | string | query | はい | 監査ログを読み取る対象のテナント。 |
| limit | integer | query | いいえ | 返すログの件数。最大 10000、デフォルトは 1000。 |
| skip | integer | query | いいえ | ページングのためにスキップするログの件数。 |
| order | string | query | いいえ | イベント時刻のソート方向。デフォルトは DESC(新しい順)。 |
| after | integer | query | いいえ |  |
| before | integer | query | いいえ |  |
| username | string | query | いいえ | このユーザー名によって実行されたイベントのみを返します。 |
| ip | string | query | いいえ | この IP アドレスからのイベントのみを返します。 |
| crudType | string | query | いいえ | このタイプのイベントのみを返します:c、r、u、d、または login。 |
| resourceName | string | query | いいえ | このリソース(例:User や Moderator)のイベントのみを返します。 |
| targetId | string | query | いいえ | 影響を受けたオブジェクトがこの id を持つイベントのみを返します。 |
| target | string | query | いいえ | 影響を受けたオブジェクトのラベル(例:ユーザー名やメールアドレス)に対する大文字小文字を区別しない部分一致。 |
| includeManagedTenants | boolean | query | いいえ | このテナントが管理するテナントのイベントも返します。 |

## レスポンス

戻り値:[`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetAuditLogsResponse.php)

## 例

[inline-code-attrs-start title = 'getAuditLogs の例'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// API キー認証の設定: api_key
$config = FastComments\Client\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// 必要に応じて、以下のコメントを解除して API キーのプレフィックス(例: Bearer)を設定してください
// $config = FastComments\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new FastComments\Client\Api\DefaultApi(
    // カスタム HTTP クライアントを使用したい場合は、`GuzzleHttp\ClientInterface` を実装したクライアントを渡してください。
    // これは省略可能で、デフォルトとして `GuzzleHttp\Client` が使用されます。
    new GuzzleHttp\Client(),
    $config
);

$tenant_id = 'tenant_id_example'; // string | 監査ログを読み取る対象のテナント。
$options = [
    'limit' => 56, // int | 返すログの件数。最大 10000、デフォルトは 1000。
    'skip' => 56, // int | ページングのためにスキップするログの件数。
    'order' => new \FastComments\Client\Model\\FastComments\Client\Model\SORTDIR(), // \FastComments\Client\Model\SORTDIR | イベント時刻のソート方向。デフォルトは DESC(新しい順)。
    'after' => 56, // int
    'before' => 56, // int
    'username' => 'username_example', // string | このユーザー名によって実行されたイベントのみを返します。
    'ip' => 'ip_example', // string | この IP アドレスからのイベントのみを返します。
    'crud_type' => 'crud_type_example', // string | このタイプのイベントのみを返します:c、r、u、d、または login。
    'resource_name' => 'resource_name_example', // string | このリソース(例:User や Moderator)のイベントのみを返します。
    'target_id' => 'target_id_example', // string | 影響を受けたオブジェクトがこの id を持つイベントのみを返します。
    'target' => 'target_example', // string | 影響を受けたオブジェクトのラベル(例:ユーザー名やメールアドレス)に対する大文字小文字を区別しない部分一致。
    'include_managed_tenants' => True, // bool | このテナントが管理するテナントのイベントも返します。
];


try {
    $result = $apiInstance->getAuditLogs($tenant_id, $options);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->getAuditLogs: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]
指定されたコメントをウィジェットのロケールに翻訳します。対応するウィジェットカスタマイズルールで「Comment Translation」が「Automatic」または「Manual」に設定されている場合にのみ利用可能です。

## パラメーター

| 名前 | 型 | 場所 | 必須 | 説明 |
|------|------|----------|----------|-------------|
| tenantId | string | path | はい |  |
| urlId | string | query | はい |  |
| sso | string | query | いいえ |  |
| locale | string | query | いいえ |  |

## レスポンス

戻り値: [`CommentTranslationsResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/CommentTranslationsResponse.php)

## 例

[inline-code-attrs-start title = 'translateComments の例'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FastComments\Client\Api\PublicApi(
    // カスタムHTTPクライアントを使用したい場合は、`GuzzleHttp\ClientInterface`を実装したクライアントを渡してください。
    // これは省略可能で、デフォルトとして`GuzzleHttp\Client`が使用されます。
    new GuzzleHttp\Client()
);

$tenant_id = 'tenant_id_example'; // string
$url_id = 'url_id_example'; // string
$comment_translations_request = new \FastComments\Client\Model\CommentTranslationsRequest(); // \FastComments\Client\Model\CommentTranslationsRequest
$options = [
    'sso' => 'sso_example', // string
    'locale' => 'locale_example', // string
];


try {
    $result = $apiInstance->translateComments($tenant_id, $url_id, $comment_translations_request, $options);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PublicApi->translateComments: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]
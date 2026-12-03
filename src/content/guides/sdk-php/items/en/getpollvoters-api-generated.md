Who voted for which option. Anonymous polls never answer, admins-only polls answer only for an admin or moderator.

## Parameters

| Name | Type | Location | Required | Description |
|------|------|----------|----------|-------------|
| tenantId | string | path | Yes |  |
| commentId | string | path | Yes |  |
| urlId | string | query | No |  |
| page | integer | query | No |  |
| search | string | query | No |  |
| sso | string | query | No |  |

## Response

Returns: [`GetPollVoterNamesSuccessResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetPollVoterNamesSuccessResponse.php)

## Example

[inline-code-attrs-start title = 'getPollVoters Example'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FastComments\Client\Api\PublicApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);

$tenant_id = 'tenant_id_example'; // string
$comment_id = 'comment_id_example'; // string
$options = [
    'url_id' => 'url_id_example', // string
    'page' => 56, // int
    'search' => 'search_example', // string
    'sso' => 'sso_example', // string
];


try {
    $result = $apiInstance->getPollVoters($tenant_id, $comment_id, $options);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PublicApi->getPollVoters: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]

## פרמטרים

| Name | Type | Location | Required | Description |
|------|------|----------|----------|-------------|
| tenantId | string | path | Yes |  |
| urlId | string | query | Yes |  |
| sso | string | query | No |  |
| includeUserInfo | string | query | No | כאשר מוגדר, מחזיר את המשתמשים עבור כל מזהה תגובה (אווטארים ושמות משתמש). מתקבל רק "public", אשר משמיט פרופילים פרטיים. |

## תגובה

מחזיר: [`GetV2PageReacts`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetV2PageReacts.php)

## דוגמה

[inline-code-attrs-start title = 'דוגמת getV2PageReacts'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FastComments\Client\Api\PublicApi(
    // אם ברצונך להשתמש בלקוח http מותאם אישית, העבר את הלקוח שלך אשר מממש את `GuzzleHttp\ClientInterface`.
    // זה אופציונלי, `GuzzleHttp\Client` ישמש כברירת מחדל.
    new GuzzleHttp\Client()
);

$tenant_id = 'tenant_id_example'; // string
$url_id = 'url_id_example'; // string
$options = [
    'sso' => 'sso_example', // string
    'include_user_info' => new \FastComments\Client\Model\\FastComments\Client\Model\PageReactIncludeUserInfo(), // \FastComments\Client\Model\PageReactIncludeUserInfo | כאשר מוגדר, מחזיר את המשתמשים עבור כל מזהה תגובה (אווטארים ושמות משתמש). מתקבל רק \"public\", אשר משמיט פרופילים פרטיים.
];


try {
    $result = $apiInstance->getV2PageReacts($tenant_id, $url_id, $options);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PublicApi->getV2PageReacts: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]
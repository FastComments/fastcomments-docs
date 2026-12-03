## פרמטרים

| שם | סוג | מיקום | חובה | תיאור |
|------|------|----------|----------|-------------|
| tenantId | string | path | כן |  |
| urlId | string | query | כן |  |
| sso | string | query | לא |  |
| includeUserInfo | string | query | לא | כאשר מוגדר, מחזיר את המשתמשים שאהבו את הדף (תמונות פרופיל ושמות משתמש). מתקבל רק הערך "public", אשר משמיט פרופילים פרטיים. |

## תשובה

מחזיר: [`GetV1PageLikes`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetV1PageLikes.php)

## דוגמה

[inline-code-attrs-start title = 'דוגמה ל-getV1PageLikes'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FastComments\Client\Api\PublicApi(
    // אם ברצונך להשתמש בלקוח http מותאם אישית, העבר את הלקוח שלך המיישם את `GuzzleHttp\ClientInterface`.
    // זה אופציונלי, `GuzzleHttp\Client` ישמש כברירת מחדל.
    new GuzzleHttp\Client()
);

$tenant_id = 'tenant_id_example'; // string
$url_id = 'url_id_example'; // string
$options = [
    'sso' => 'sso_example', // string
    'include_user_info' => new \FastComments\Client\Model\\FastComments\Client\Model\PageReactIncludeUserInfo(), // \FastComments\Client\Model\PageReactIncludeUserInfo | כאשר מוגדר, מחזיר את המשתמשים שאהבו את הדף (תמונות פרופיל ושמות משתמש). מתקבל רק הערך \"public\", אשר משמיט פרופילים פרטיים.
];


try {
    $result = $apiInstance->getV1PageLikes($tenant_id, $url_id, $options);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PublicApi->getV1PageLikes: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]
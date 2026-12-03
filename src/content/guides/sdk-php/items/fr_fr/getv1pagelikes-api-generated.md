## Paramètres

| Nom | Type | Emplacement | Requis | Description |
|------|------|----------|----------|-------------|
| tenantId | string | path | Oui |  |
| urlId | string | query | Oui |  |
| sso | string | query | Non |  |
| includeUserInfo | string | query | Non | Lorsqu'il est défini, renvoie les utilisateurs qui ont aimé la page (avatars et noms d'utilisateur). Seule la valeur « public » est acceptée, ce qui omet les profils privés. |

## Réponse

Renvoie : [`GetV1PageLikes`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetV1PageLikes.php)

## Exemple

[inline-code-attrs-start title = 'Exemple getV1PageLikes'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FastComments\Client\Api\PublicApi(
    // Si vous souhaitez utiliser un client http personnalisé, passez votre client qui implémente `GuzzleHttp\ClientInterface`.
    // Ceci est optionnel, `GuzzleHttp\Client` sera utilisé par défaut.
    new GuzzleHttp\Client()
);

$tenant_id = 'tenant_id_example'; // string
$url_id = 'url_id_example'; // string
$options = [
    'sso' => 'sso_example', // string
    'include_user_info' => new \FastComments\Client\Model\\FastComments\Client\Model\PageReactIncludeUserInfo(), // \FastComments\Client\Model\PageReactIncludeUserInfo | Lorsqu'il est défini, renvoie les utilisateurs qui ont aimé la page (avatars et noms d'utilisateur). Seule la valeur \"public\" est acceptée, ce qui omet les profils privés.
];


try {
    $result = $apiInstance->getV1PageLikes($tenant_id, $url_id, $options);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PublicApi->getV1PageLikes: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]
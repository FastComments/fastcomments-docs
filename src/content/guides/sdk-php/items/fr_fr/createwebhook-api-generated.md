Abonne une URL à un événement de commentaire (abonnement REST hook). Abonner à nouveau la même URL au même
événement et domaine renvoie l'abonnement existant. Les livraisons sont signées avec HMAC, voir le
guide des webhooks ; l'en-tête hérité `token` n'est jamais envoyé aux abonnements API.

## Paramètres

| Nom | Type | Emplacement | Requis | Description |
|------|------|----------|----------|-------------|
| tenantId | string | query | Oui |  |

## Réponse

Renvoie : [`CreateWebhookResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/CreateWebhookResponse.php)

## Exemple

[inline-code-attrs-start title = 'Exemple createWebhook'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: api_key
$config = FastComments\Client\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = FastComments\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new FastComments\Client\Api\DefaultApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

$tenant_id = 'tenant_id_example'; // string
$create_webhook_params = new \FastComments\Client\Model\CreateWebhookParams(); // \FastComments\Client\Model\CreateWebhookParams


try {
    $result = $apiInstance->createWebhook($tenant_id, $create_webhook_params);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->createWebhook: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]
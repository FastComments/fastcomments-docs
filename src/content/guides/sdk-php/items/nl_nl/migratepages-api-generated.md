Zet een batchtaak in de wachtrij die opmerkingen, pagina's en gerelateerde records verplaatst van de ene urlId of domain naar de andere.
"urlId"-migraties matchen alleen de exacte urlId. "domain"-migraties zoeken/vervangen de waarde in elke urlId en url.
Poll GET /api/v1/batch-jobs/{batchJobId}: zodra deze klaar is, bevat deze per-migratie resultaten en een undoId.

## Parameters

| Naam | Type | Locatie | Verplicht | Beschrijving |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja |  |

## Response

Geeft terug: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/QueuePageMigrationJobAPIResponse.php)

## Voorbeeld

[inline-code-attrs-start title = 'migratePages Voorbeeld'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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
$migrate_api_pages_data = new \FastComments\Client\Model\MigrateAPIPagesData(); // \FastComments\Client\Model\MigrateAPIPagesData


try {
    $result = $apiInstance->migratePages($tenant_id, $migrate_api_pages_data);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->migratePages: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]
Ustvari paketno opravilo, ki razveljavi vsako migracijo iz enega opravila migrate-pages, od najnovejše naprej. Na voljo 90 dni.
Zapisi, spremenjeni od migracije, ostanejo nedotaknjeni, tako da kasnejše urejanje ni nikoli prepisano.
Za števila obnovljenih/izpuščenih poizvedi GET /api/v1/batch-jobs/{batchJobId}.

## Parametri

| Ime | Vrsta | Lokacija | Obvezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da |  |
| undoId | string | path | Da |  |

## Odgovor

Vrne: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/QueuePageMigrationJobAPIResponse.php)

## Primer

[inline-code-attrs-start title = 'Primer undoPageMigrations'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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
$undo_id = 'undo_id_example'; // string


try {
    $result = $apiInstance->undoPageMigrations($tenant_id, $undo_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->undoPageMigrations: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]
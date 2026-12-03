Uvrsti paketno opravilo, ki premakne komentarje, strani in povezane zapise z enega urlId ali domene na drugega.
Migracije "urlId" se ujemajo samo z natančnim urlId. Migracije "domain" poiščejo/zamenjajo vrednost v vsakem urlId in url.
Poizvedi GET /api/v1/batch-jobs/{batchJobId}: ko je opravilo končano, vsebuje rezultate posameznih migracij in undoId.

## Parametri

| Ime | Vrsta | Lokacija | Obvezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da |  |

## Odgovor

Vrne: `QueuePageMigrationJobAPIResponse`

## Primer

[inline-code-attrs-start title = 'Primer migratePages'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final migrateAPIPagesData = MigrateAPIPagesData(); // MigrateAPIPagesData | 

try {
    final result = api_instance.migratePages(tenantId, migrateAPIPagesData);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->migratePages: $e\n');
}
[inline-code-end]
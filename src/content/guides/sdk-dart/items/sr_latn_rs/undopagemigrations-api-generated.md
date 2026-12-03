Postavlja batch posao koji poništava svaku migraciju iz jednog migrate-pages posla, od najnovije ka starijim. Dostupno 90 dana.
Zapisi promenjeni od migracije se ne diraju, tako da kasnija izmena nikada neće biti prebrisana.
Osluškujte GET /api/v1/batch-jobs/{batchJobId} za broj vraćenih/preskočenih zapisa.

## Parametri

| Ime | Tip | Lokacija | Obavezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da |  |
| undoId | string | path | Da |  |

## Odgovor

Vraća: `QueuePageMigrationJobAPIResponse`

## Primer

[inline-code-attrs-start title = 'undoPageMigrations primer'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Konfiguriši API key autorizaciju: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// otkomentiši ispod da podesiš prefiks (npr. Bearer) za API key, ako je potrebno
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final undoId = undoId_example; // String | 

try {
    final result = api_instance.undoPageMigrations(tenantId, undoId);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->undoPageMigrations: $e\n');
}
[inline-code-end]
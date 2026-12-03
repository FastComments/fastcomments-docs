Postavlja batch posao koji poništava svaku migraciju iz jednog migrate-pages posla, od najnovije prema najstarijoj. Dostupno 90 dana.
Zapisi promijenjeni od migracije ostaju netaknuti, tako da kasnija izmjena nikada nije prebrisana.
Ispitujte GET /api/v1/batch-jobs/{batchJobId} za broj vraćenih/preskočenih zapisa.

## Parametri

| Naziv | Tip | Lokacija | Obavezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da |  |
| undoId | string | path | Da |  |

## Odgovor

Vraća: `QueuePageMigrationJobAPIResponse`

## Primjer

[inline-code-attrs-start title = 'undoPageMigrations primjer'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Konfigurirajte API ključ autorizaciju: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// otkomentirajte dolje za postavljanje prefiksa (npr. Bearer) za API ključ, ako je potrebno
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
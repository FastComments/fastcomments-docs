Uvrsti paketno opravilo, ki obrne vsako migracijo iz enega opravila migrate-pages, od najnovejše naprej. Na voljo 90 dni.
Zapisi, spremenjeni od migracije, ostanejo nedotaknjeni, tako da kasnejše urejanje ni nikoli prepisano.
Anketiraj GET /api/v1/batch-jobs/{batchJobId} za števila obnovljenih/izpuščenih.

## Parametri

| Ime | Vrsta | Lokacija | Obvezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da |  |
| undoId | string | path | Da |  |

## Odgovor

Vrne: `QueuePageMigrationJobAPIResponse`

## Primer

[inline-code-attrs-start title = 'Primer undoPageMigrations'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Konfiguriraj avtorizacijo API ključa: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// odkomentiraj spodaj za nastavitev predpone (npr. Bearer) za API ključ, če je potrebno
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
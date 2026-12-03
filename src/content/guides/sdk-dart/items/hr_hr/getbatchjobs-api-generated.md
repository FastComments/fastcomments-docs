Grupni poslovi stanara (uvozi, izvozi, migracije stranica...), od najnovijih.

## Parametri

| Naziv | Tip | Lokacija | Obavezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da |  |
| type | string | query | Ne | Samo poslovi ovog tipa, npr. migrate-pages. |
| status | string | query | Ne | Samo poslovi u ovom statusu: requested, running, success ili failed. |
| skip | integer | query | Ne | Koliko poslova preskočiti, za paginaciju. |

## Odgovor

Vraća: `GetBatchJobsAPIResponse`

## Primjer

[inline-code-attrs-start title = 'getBatchJobs primjer'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Konfiguriraj API ključ autorizaciju: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// otkomentiraj dolje za postavljanje prefiksa (npr. Bearer) za API ključ, ako je potrebno
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final type = type_example; // String | Samo poslovi ovog tipa, npr. migrate-pages.
final status = status_example; // String | Samo poslovi u ovom statusu: requested, running, success ili failed.
final skip = 56; // int | Koliko poslova preskočiti, za paginaciju.

try {
    final result = api_instance.getBatchJobs(tenantId, GetBatchJobsOptions(type: type, status: status, skip: skip));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getBatchJobs: $e\n');
}
[inline-code-end]
Bir urlId veya domain'den diğerine yorumları, sayfaları ve ilgili kayıtları taşıyan bir toplu iş (batch job) kuyruğa alır.
"urlId" migrasyonları yalnızca tam eşleşen urlId ile çalışır. "domain" migrasyonları her urlId ve url içindeki değeri bul/değiştir yapar.
GET /api/v1/batch-jobs/{batchJobId} uç noktasını sorgulayın: işlem tamamlandığında migrasyon başına sonuçları ve bir undoId içerir.

## Parametreler

| Ad | Tür | Konum | Zorunlu | Açıklama |
|------|------|----------|----------|-------------|
| tenantId | string | query | Evet |  |

## Yanıt

Döndürür: `QueuePageMigrationJobAPIResponse`

## Örnek

[inline-code-attrs-start title = 'migratePages Örneği'; type = ''; isFunctional = false; inline-code-attrs-end]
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
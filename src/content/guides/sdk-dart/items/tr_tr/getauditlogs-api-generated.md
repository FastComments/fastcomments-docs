## Parametreler

| Ad | Tür | Konum | Zorunlu | Açıklama |
|------|------|----------|----------|-------------|
| tenantId | string | query | Evet | Denetim kayıtlarının okunacağı kiracı (tenant). |
| limit | integer | query | Hayır | Kaç kayıt döndürülecek. Maksimum 10000, varsayılan 1000. |
| skip | integer | query | Hayır | Sayfalama için atlanacak kayıt sayısı. |
| order | string | query | Hayır | Olay zamanına göre sıralama yönü. Varsayılan DESC (en yeni önce). |
| after | integer | query | Hayır |  |
| before | integer | query | Hayır |  |
| username | string | query | Hayır | Yalnızca bu kullanıcı adı tarafından gerçekleştirilen olayları döndür. |
| ip | string | query | Hayır | Yalnızca bu IP adresinden gelen olayları döndür. |
| crudType | string | query | Hayır | Yalnızca bu türdeki olayları döndür: c, r, u, d veya login. |
| resourceName | string | query | Hayır | Yalnızca bu kaynakla ilgili olayları döndür, örn. User veya Moderator. |
| targetId | string | query | Hayır | Yalnızca etkilenen nesnesi bu id'ye sahip olan olayları döndür. |
| target | string | query | Hayır | Etkilenen nesnenin etiketi üzerinde büyük/küçük harfe duyarsız alt dize eşleşmesi, örn. bir kullanıcı adı veya e-posta. |
| includeManagedTenants | boolean | query | Hayır | Bu kiracının yönettiği kiracılardan gelen olayları da döndür. |

## Yanıt

Döndürür: `GetAuditLogsResponse`

## Örnek

[inline-code-attrs-start title = 'getAuditLogs Örneği'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | Denetim kayıtlarının okunacağı kiracı (tenant).
final limit = 56; // int | Kaç kayıt döndürülecek. Maksimum 10000, varsayılan 1000.
final skip = 56; // int | Sayfalama için atlanacak kayıt sayısı.
final order = ; // SORTDIR | Olay zamanına göre sıralama yönü. Varsayılan DESC (en yeni önce).
final after = 789; // int | 
final before = 789; // int | 
final username = username_example; // String | Yalnızca bu kullanıcı adı tarafından gerçekleştirilen olayları döndür.
final ip = ip_example; // String | Yalnızca bu IP adresinden gelen olayları döndür.
final crudType = crudType_example; // String | Yalnızca bu türdeki olayları döndür: c, r, u, d veya login.
final resourceName = resourceName_example; // String | Yalnızca bu kaynakla ilgili olayları döndür, örn. User veya Moderator.
final targetId = targetId_example; // String | Yalnızca etkilenen nesnesi bu id'ye sahip olan olayları döndür.
final target = target_example; // String | Etkilenen nesnenin etiketi üzerinde büyük/küçük harfe duyarsız alt dize eşleşmesi, örn. bir kullanıcı adı veya e-posta.
final includeManagedTenants = true; // bool | Bu kiracının yönettiği kiracılardan gelen olayları da döndür.

try {
    final result = api_instance.getAuditLogs(tenantId, GetAuditLogsOptions(limit: limit, skip: skip, order: order, after: after, before: before, username: username, ip: ip, crudType: crudType, resourceName: resourceName, targetId: targetId, target: target, includeManagedTenants: includeManagedTenants));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getAuditLogs: $e\n');
}
[inline-code-end]
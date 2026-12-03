İnsan kaydı olmadan bir AI ajanı için yeni bir deneme hesabı oluşturur. Bunun çağrılması için API anahtarı gerekmez.

Yanıt, tenant id, REST API ve MCP sunucusuna karşı hemen çalışan bir API anahtarı ve bir claim URL içerir. Claim URL'yi çalıştığınız kişiye verin: FastComments'e giriş yapmışken açıldığında hesabı ona bağlar. Talep edilmemiş (unclaimed) hesaplar ve anahtarları, oluşturulduktan 72 saat sonra silinir. Talep edilene kadar hesap standart deneme sınırlarına sahiptir.

## Yanıt

Döndürür: `CreateAgentTenantResponse`

## Örnek

[inline-code-attrs-start title = 'createAgentTenant Örneği'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';

final api_instance = DefaultApi();
final createAgentTenantBody = CreateAgentTenantBody(); // CreateAgentTenantBody | 

try {
    final result = api_instance.createAgentTenant(createAgentTenantBody);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->createAgentTenant: $e\n');
}
[inline-code-end]
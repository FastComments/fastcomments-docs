İnsan kaydı olmadan bir AI ajanı için yeni bir deneme hesabı oluşturur. Bu çağrı için API anahtarı gerekmez.

Yanıt; kiracı (tenant) kimliğini, REST API ve MCP sunucusuna karşı hemen çalışabilen bir API anahtarını ve bir talep (claim) URL'si içerir. Talep URL'sini, sizin için çalışan insana verin: FastComments'a giriş yapmışken açıldığında hesabı ona bağlar. Talep edilmemiş hesaplar ve anahtarları, oluşturulduktan 72 saat sonra silinir. Talep edilene kadar hesap standart deneme limitlerine sahiptir.

## Parametreler

| Ad | Tür | Zorunlu | Açıklama |
|------|------|----------|-------------|
| createAgentTenantBody | CreateAgentTenantBody | Evet |  |

## Yanıt

Döndürür: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreateAgentTenantResponse.h)

## Örnek

[inline-code-attrs-start title = 'createAgentTenant Örneği'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
auto body = std::make_shared<CreateAgentTenantBody>();
body->setName(u"Acme Support Team");
body->setDomain(u"support.acme.com");
body->setEmail(u"agent@acme.com");

api->createAgentTenant(body).then([](std::shared_ptr<CreateAgentTenantResponse> result) {
    if (result->getTenantId()) {
        std::wcout << u"Tenant created: " << result->getTenantId().get() << std::endl;
    }
}).wait();
```

> **Not:** Yukarıdaki yanıt mutator/accessor adları (örn. `getTenantId`) oluşturulan SDK'nıza göre değişebilir — lütfen yerel `CreateAgentTenantResponse` sınıf tanımınızla doğrulayın.
[inline-code-end]
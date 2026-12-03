İnsan kaydı olmadan bir AI ajanı için yeni bir deneme hesabı oluşturur. Bunu çağırmak için API anahtarı gerekmez.

Yanıt, kiracı (tenant) kimliğini, REST API'si ve MCP sunucusuna karşı hemen çalışan bir API anahtarını ve bir talep (claim) URL'si içerir. Talep URL'sini, sizin için çalışan insana verin: FastComments'ta oturum açmışken açılması, hesabı ona bağlar. Talep edilmemiş hesaplar ve anahtarları, oluşturulduktan 72 saat sonra silinir. Talep edilene kadar, hesap standart deneme sınırlarına sahiptir.

## Parametreler

| Ad | Tür | Zorunlu | Açıklama |
|------|------|----------|-------------|
| create_agent_tenant_body | models::CreateAgentTenantBody | Evet |  |

## Yanıt

Döndürür: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_agent_tenant_response.rs)

## Örnek

[inline-code-attrs-start title = 'create_agent_tenant Örneği'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let body = models::CreateAgentTenantBody {
    name: Some("acme-corp-support".to_string()),
    domain: Some("support.acme-corp.com".to_string()),
    plan: Some("enterprise".to_string()),
    contact_email: Some("admin@acme-corp.com".to_string()),
    status: Some(models::ApiStatus::Active),
};

let params = CreateAgentTenantParams {
    create_agent_tenant_body: body,
};

let response: CreateAgentTenantResponse = create_agent_tenant(&configuration, params).await?;

println!("Agent tenant created: {:?}", response);
[inline-code-end]
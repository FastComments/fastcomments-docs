## Parametry

| Nazwa | Typ | Wymagany | Opis |
|------|------|----------|-------------|
| tenant_id | String | Tak |  |
| sso | String | Nie |  |

## Odpowiedź

Zwraca: [`GetTenantManualBadgesResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_tenant_manual_badges_response.rs)

## Przykład

[inline-code-attrs-start title = 'Przykład get_manual_badges'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let params = GetManualBadgesParams {
    tenant_id: String::from("acme-corp-tenant"),
    sso: Some(String::from("abc123def456")),
};

let badges_response: GetTenantManualBadgesResponse =
    get_manual_badges(&configuration, params).await?;

for badge in &badges_response.badges {
    println!("Odznaka: {} (przyznana użytkownikowi {})", badge.name, badge.user_id);
}
[inline-code-end]
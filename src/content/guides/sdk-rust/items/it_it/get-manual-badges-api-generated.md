## Parametri

| Nome | Tipo | Obbligatorio | Descrizione |
|------|------|----------|-------------|
| tenant_id | String | Sì |  |
| sso | String | No |  |

## Risposta

Restituisce: [`GetTenantManualBadgesResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_tenant_manual_badges_response.rs)

## Esempio

[inline-code-attrs-start title = 'Esempio di get_manual_badges'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let params = GetManualBadgesParams {
    tenant_id: String::from("acme-corp-tenant"),
    sso: Some(String::from("abc123def456")),
};

let badges_response: GetTenantManualBadgesResponse =
    get_manual_badges(&configuration, params).await?;

for badge in &badges_response.badges {
    println!("Badge: {} (awarded to {})", badge.name, badge.user_id);
}
[inline-code-end]
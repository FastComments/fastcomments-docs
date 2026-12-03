## Parametry

| Nazwa | Typ | Wymagany | Opis |
|------|------|----------|-------------|
| tenant_id | String | Tak |  |
| limit | f64 | Nie |  |
| skip | f64 | Nie |  |
| order | models::SortDir | Nie |  |
| after | f64 | Nie |  |
| before | f64 | Nie |  |

## Odpowiedź

Zwraca: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_audit_logs_response.rs)

## Przykład

[inline-code-attrs-start title = 'Przykład get_audit_logs'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let params = GetAuditLogsParams {
    tenant_id: "acme-corp-tenant".to_string(),
    limit: Some(50.0),
    skip: Some(0.0),
    order: Some(models::SortDir::Desc),
    after: Some(1704067200000.0),
    before: Some(1735689600000.0),
};

let response: GetAuditLogsResponse = get_audit_logs(&configuration, params).await?;

for log in response.logs {
    println!("action: {}, user: {}", log.action, log.user_name);
}
[inline-code-end]
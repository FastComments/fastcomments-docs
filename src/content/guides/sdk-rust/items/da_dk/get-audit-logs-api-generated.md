## Parametre

| Navn | Type | Påkrævet | Beskrivelse |
|------|------|----------|-------------|
| tenant_id | String | Ja |  |
| limit | f64 | Nej |  |
| skip | f64 | Nej |  |
| order | models::SortDir | Nej |  |
| after | f64 | Nej |  |
| before | f64 | Nej |  |

## Svar

Returnerer: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_audit_logs_response.rs)

## Eksempel

[inline-code-attrs-start title = 'get_audit_logs Eksempel'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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
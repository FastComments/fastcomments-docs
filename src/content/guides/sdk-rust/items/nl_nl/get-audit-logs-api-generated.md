## Parameters

| Naam | Type | Verplicht | Beschrijving |
|------|------|----------|-------------|
| tenant_id | String | Ja |  |
| limit | f64 | Nee |  |
| skip | f64 | Nee |  |
| order | models::SortDir | Nee |  |
| after | f64 | Nee |  |
| before | f64 | Nee |  |

## Response

Retourneert: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_audit_logs_response.rs)

## Voorbeeld

[inline-code-attrs-start title = 'get_audit_logs Voorbeeld'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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
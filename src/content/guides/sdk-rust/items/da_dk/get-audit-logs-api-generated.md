## Parametre

| Navn | Type | Påkrævet | Beskrivelse |
|------|------|----------|-------------|
| tenant_id | String | Ja |  |
| limit | i32 | Nej |  |
| skip | i32 | Nej |  |
| order | models::SortDir | Nej |  |
| after | i64 | Nej |  |
| before | i64 | Nej |  |
| username | String | Nej |  |
| ip | String | Nej |  |
| crud_type | String | Nej |  |
| resource_name | String | Nej |  |
| target_id | String | Nej |  |
| target | String | Nej |  |
| include_managed_tenants | bool | Nej |  |

## Svar

Returnerer: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_audit_logs_response.rs)

## Eksempel

[inline-code-attrs-start title = 'get_audit_logs Eksempel'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let params = GetAuditLogsParams {
    tenant_id: "acme-corp-tenant".to_string(),
    limit: Some(50),
    skip: Some(0),
    order: Some(models::SortDir::Desc),
    after: Some(1704067200000),
    before: Some(1706745600000),
    username: Some("admin@acme-corp.com".to_string()),
    ip: None,
    crud_type: Some("update".to_string()),
    resource_name: Some("user".to_string()),
    target_id: Some("usr_7f3a9b2c".to_string()),
    target: None,
    include_managed_tenants: Some(false),
};

let response: GetAuditLogsResponse = get_audit_logs(&configuration, params).await?;

for log in response.logs.iter() {
    println!("{}: {} {}", log.time, log.crud_type, log.resource_name);
}
[inline-code-end]
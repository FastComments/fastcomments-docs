## Parameter

| Name | Typ | Erforderlich | Beschreibung |
|------|------|----------|-------------|
| tenant_id | String | Ja |  |
| limit | i32 | Nein |  |
| skip | i32 | Nein |  |
| order | models::SortDir | Nein |  |
| after | i64 | Nein |  |
| before | i64 | Nein |  |
| username | String | Nein |  |
| ip | String | Nein |  |
| crud_type | String | Nein |  |
| resource_name | String | Nein |  |
| target_id | String | Nein |  |
| target | String | Nein |  |
| include_managed_tenants | bool | Nein |  |

## Antwort

Gibt zurück: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_audit_logs_response.rs)

## Beispiel

[inline-code-attrs-start title = 'get_audit_logs Beispiel'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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
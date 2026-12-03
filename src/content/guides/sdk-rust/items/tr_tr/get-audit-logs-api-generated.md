## Parametreler

| Ad | Tür | Zorunlu | Açıklama |
|------|------|----------|-------------|
| tenant_id | String | Evet |  |
| limit | i32 | Hayır |  |
| skip | i32 | Hayır |  |
| order | models::SortDir | Hayır |  |
| after | i64 | Hayır |  |
| before | i64 | Hayır |  |
| username | String | Hayır |  |
| ip | String | Hayır |  |
| crud_type | String | Hayır |  |
| resource_name | String | Hayır |  |
| target_id | String | Hayır |  |
| target | String | Hayır |  |
| include_managed_tenants | bool | Hayır |  |

## Yanıt

Döndürür: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_audit_logs_response.rs)

## Örnek

[inline-code-attrs-start title = 'get_audit_logs Örneği'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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
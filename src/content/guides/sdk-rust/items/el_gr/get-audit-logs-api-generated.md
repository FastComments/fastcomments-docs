## Παράμετροι

| Όνομα | Τύπος | Απαιτείται | Περιγραφή |
|------|------|----------|-------------|
| tenant_id | String | Ναι |  |
| limit | i32 | Όχι |  |
| skip | i32 | Όχι |  |
| order | models::SortDir | Όχι |  |
| after | i64 | Όχι |  |
| before | i64 | Όχι |  |
| username | String | Όχι |  |
| ip | String | Όχι |  |
| crud_type | String | Όχι |  |
| resource_name | String | Όχι |  |
| target_id | String | Όχι |  |
| target | String | Όχι |  |
| include_managed_tenants | bool | Όχι |  |

## Απάντηση

Επιστρέφει: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_audit_logs_response.rs)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα get_audit_logs'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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
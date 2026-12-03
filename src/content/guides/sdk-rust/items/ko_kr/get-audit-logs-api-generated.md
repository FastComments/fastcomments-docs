## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenant_id | String | 예 |  |
| limit | i32 | 아니요 |  |
| skip | i32 | 아니요 |  |
| order | models::SortDir | 아니요 |  |
| after | i64 | 아니요 |  |
| before | i64 | 아니요 |  |
| username | String | 아니요 |  |
| ip | String | 아니요 |  |
| crud_type | String | 아니요 |  |
| resource_name | String | 아니요 |  |
| target_id | String | 아니요 |  |
| target | String | 아니요 |  |
| include_managed_tenants | bool | 아니요 |  |

## 응답

반환값: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_audit_logs_response.rs)

## 예제

[inline-code-attrs-start title = 'get_audit_logs 예제'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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
## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenant_id | String | हाँ |  |
| limit | i32 | नहीं |  |
| skip | i32 | नहीं |  |
| order | models::SortDir | नहीं |  |
| after | i64 | नहीं |  |
| before | i64 | नहीं |  |
| username | String | नहीं |  |
| ip | String | नहीं |  |
| crud_type | String | नहीं |  |
| resource_name | String | नहीं |  |
| target_id | String | नहीं |  |
| target | String | नहीं |  |
| include_managed_tenants | bool | नहीं |  |

## प्रतिक्रिया

रिटर्न: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_audit_logs_response.rs)

## उदाहरण

[inline-code-attrs-start title = 'get_audit_logs उदाहरण'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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
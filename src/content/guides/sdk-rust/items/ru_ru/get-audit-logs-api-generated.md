## Параметры

| Имя | Тип | Обязательный | Описание |
|------|------|----------|-------------|
| tenant_id | String | Да |  |
| limit | i32 | Нет |  |
| skip | i32 | Нет |  |
| order | models::SortDir | Нет |  |
| after | i64 | Нет |  |
| before | i64 | Нет |  |
| username | String | Нет |  |
| ip | String | Нет |  |
| crud_type | String | Нет |  |
| resource_name | String | Нет |  |
| target_id | String | Нет |  |
| target | String | Нет |  |
| include_managed_tenants | bool | Нет |  |

## Ответ

Возвращает: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_audit_logs_response.rs)

## Пример

[inline-code-attrs-start title = 'Пример get_audit_logs'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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
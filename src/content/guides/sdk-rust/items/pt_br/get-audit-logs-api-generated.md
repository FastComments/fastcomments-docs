## Parâmetros

| Nome | Tipo | Obrigatório | Descrição |
|------|------|----------|-------------|
| tenant_id | String | Sim |  |
| limit | i32 | Não |  |
| skip | i32 | Não |  |
| order | models::SortDir | Não |  |
| after | i64 | Não |  |
| before | i64 | Não |  |
| username | String | Não |  |
| ip | String | Não |  |
| crud_type | String | Não |  |
| resource_name | String | Não |  |
| target_id | String | Não |  |
| target | String | Não |  |
| include_managed_tenants | bool | Não |  |

## Resposta

Retorna: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_audit_logs_response.rs)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de get_audit_logs'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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
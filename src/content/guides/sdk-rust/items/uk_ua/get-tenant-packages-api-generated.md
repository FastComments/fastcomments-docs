## Параметри

| Назва | Тип | Обов'язковий | Опис |
|------|------|----------|-------------|
| tenant_id | String | Так |  |
| skip | f64 | Ні |  |

## Відповідь

Повертає: [`GetTenantPackagesResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_tenant_packages_response.rs)

## Приклад

[inline-code-attrs-start title = 'Приклад get_tenant_packages'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let params = GetTenantPackagesParams {
    tenant_id: String::from("acme-corp-tenant"),
    skip: Some(0.0),
};

let packages: GetTenantPackagesResponse = get_tenant_packages(&configuration, params).await?;
[inline-code-end]
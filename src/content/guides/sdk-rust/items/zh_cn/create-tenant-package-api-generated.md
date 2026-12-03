## 参数

| 名称 | 类型 | 必填 | 描述 |
|------|------|----------|-------------|
| tenant_id | String | 是 |  |
| create_tenant_package_body | models::CreateTenantPackageBody | 是 |  |

## 响应

返回：[`CreateTenantPackageResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_tenant_package_response.rs)

## 示例

[inline-code-attrs-start title = 'create_tenant_package 示例'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let body = models::CreateTenantPackageBody {
    name: Some("Pro Plan".to_string()),
    billing_cycle: Some("monthly".to_string()),
    price: Some(49.99),
    currency: Some("USD".to_string()),
    is_active: Some(true),
    max_sites: Some(10),
    max_page_views: Some(500_000),
    ..Default::default()
};

let params = CreateTenantPackageParams {
    tenant_id: "acme-corp-tenant".to_string(),
    create_tenant_package_body: body,
};

let response = create_tenant_package(&configuration, params).await?;

println!("Created package: {} with status {:?}", response.id, response.status);
[inline-code-end]
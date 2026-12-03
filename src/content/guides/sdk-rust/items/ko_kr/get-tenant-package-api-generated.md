## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenant_id | String | 예 |  |
| id | String | 예 |  |

## 응답

반환값: [`GetTenantPackageResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_tenant_package_response.rs)

## 예제

[inline-code-attrs-start title = 'get_tenant_package 예제'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let params = GetTenantPackageParams {
    tenant_id: String::from("acme-corp-tenant"),
    id: String::from("pkg-premium-annual"),
};

let response: GetTenantPackageResponse = get_tenant_package(&configuration, params).await?;

let status: ApiStatus = response.status;
let package: ApiTenantPackage = response.tenant_package;

println!("Package status: {:?}", status);
println!("Package ID: {}", package.id);
[inline-code-end]
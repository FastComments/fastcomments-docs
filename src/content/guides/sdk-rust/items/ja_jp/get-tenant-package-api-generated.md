## パラメータ

| 名前 | 型 | 必須 | 説明 |
|------|------|----------|-------------|
| tenant_id | String | はい |  |
| id | String | はい |  |

## レスポンス

戻り値: [`GetTenantPackageResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_tenant_package_response.rs)

## 例

[inline-code-attrs-start title = 'get_tenant_package の例'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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
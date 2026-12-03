## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenant_id | String | हाँ |  |
| id | String | हाँ |  |

## प्रतिक्रिया

लौटाता है: [`GetTenantPackageResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_tenant_package_response.rs)

## उदाहरण

[inline-code-attrs-start title = 'get_tenant_package उदाहरण'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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
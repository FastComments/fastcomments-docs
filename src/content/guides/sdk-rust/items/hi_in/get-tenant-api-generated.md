## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenant_id | String | हाँ |  |
| id | String | हाँ |  |

## प्रतिक्रिया

लौटाता है: [`GetTenantResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_tenant_response.rs)

## उदाहरण

[inline-code-attrs-start title = 'get_tenant उदाहरण'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let tenant_id: String = String::from("acme-corp-tenant");
let site_id: String = String::from("blog-prod-001");

let params: GetTenantParams = GetTenantParams {
    tenant_id,
    id: site_id,
};

let configuration: configuration::Configuration = configuration::Configuration::default();

let tenant_response: GetTenantResponse = get_tenant(&configuration, params).await?;

let status: Option<String> = tenant_response.status;
let tenant: ApiTenant = tenant_response.tenant.unwrap();

println!("Tenant name: {}", tenant.name.unwrap_or_default());
println!("Status: {}", status.unwrap_or_default());
[inline-code-end]
## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenant_id | String | हाँ |  |
| skip | f64 | नहीं |  |

## प्रतिक्रिया

लौटाता है: [`GetTenantPackagesResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_tenant_packages_response.rs)

## उदाहरण

[inline-code-attrs-start title = 'get_tenant_packages उदाहरण'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let params = GetTenantPackagesParams {
    tenant_id: String::from("acme-corp-tenant"),
    skip: Some(0.0),
};

let packages: GetTenantPackagesResponse = get_tenant_packages(&configuration, params).await?;
[inline-code-end]
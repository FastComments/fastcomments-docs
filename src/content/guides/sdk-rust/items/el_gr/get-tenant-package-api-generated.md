## Παράμετροι

| Όνομα | Τύπος | Απαιτείται | Περιγραφή |
|------|------|----------|-------------|
| tenant_id | String | Ναι |  |
| id | String | Ναι |  |

## Απάντηση

Επιστρέφει: [`GetTenantPackageResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_tenant_package_response.rs)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα get_tenant_package'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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
## Parametri

| Ime | Vrsta | Obvezno | Opis |
|------|------|----------|-------------|
| tenant_id | String | Da |  |
| skip | f64 | Ne |  |

## Odgovor

Vrne: [`GetTenantPackagesResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_tenant_packages_response.rs)

## Primer

[inline-code-attrs-start title = 'Primer get_tenant_packages'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let params = GetTenantPackagesParams {
    tenant_id: String::from("acme-corp-tenant"),
    skip: Some(0.0),
};

let packages: GetTenantPackagesResponse = get_tenant_packages(&configuration, params).await?;
[inline-code-end]
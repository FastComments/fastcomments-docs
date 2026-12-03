## Parametri

| Nome | Tipo | Richiesto | Descrizione |
|------|------|----------|-------------|
| tenant_id | String | Sì |  |
| meta | String | No |  |
| skip | f64 | No |  |

## Risposta

Restituisce: [`GetTenantsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_tenants_response.rs)

## Esempio

[inline-code-attrs-start title = 'Esempio di get_tenants'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async fn example_get_tenants(configuration: &configuration::Configuration) -> Result<(), Error> {
    let params = GetTenantsParams {
        tenant_id: String::from("demo_tenant_id"),
        meta: Some(String::from("true")),
        skip: Some(0.0),
    };

    let tenants = get_tenants(configuration, params).await?;

    for tenant in tenants.tenants.iter() {
        println!("Tenant: {}", tenant.name.clone().unwrap_or_default());
    }

    Ok(())
}
[inline-code-end]
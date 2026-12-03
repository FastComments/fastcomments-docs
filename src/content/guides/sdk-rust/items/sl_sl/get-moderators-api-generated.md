## Parametri

| Ime | Vrsta | Obvezno | Opis |
|------|------|----------|-------------|
| tenant_id | String | Da |  |
| skip | f64 | Ne |  |

## Odgovor

Vrne: [`GetModeratorsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_moderators_response.rs)

## Primer

[inline-code-attrs-start title = 'Primer za get_moderators'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async fn list_moderators() -> Result<(), Error> {
    let configuration = configuration::Configuration::default();

    let params = GetModeratorsParams {
        tenant_id: String::from("acme-corp-tenant"),
        skip: Some(0.0),
    };

    let response: GetModeratorsResponse = get_moderators(&configuration, params).await?;

    for moderator in response.moderators.iter() {
        println!("Moderator: {}", moderator.name);
    }

    Ok(())
}
[inline-code-end]
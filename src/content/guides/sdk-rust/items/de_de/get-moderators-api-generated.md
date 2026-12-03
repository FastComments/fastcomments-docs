## Parameter

| Name | Typ | Erforderlich | Beschreibung |
|------|------|----------|-------------|
| tenant_id | String | Ja |  |
| skip | f64 | Nein |  |

## Antwort

Gibt zurück: [`GetModeratorsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_moderators_response.rs)

## Beispiel

[inline-code-attrs-start title = 'get_moderators Beispiel'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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
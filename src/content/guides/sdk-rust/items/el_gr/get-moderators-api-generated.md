## Παράμετροι

| Όνομα | Τύπος | Απαιτείται | Περιγραφή |
|------|------|----------|-------------|
| tenant_id | String | Ναι |  |
| skip | f64 | Όχι |  |

## Απάντηση

Επιστρέφει: [`GetModeratorsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_moderators_response.rs)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα get_moderators'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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
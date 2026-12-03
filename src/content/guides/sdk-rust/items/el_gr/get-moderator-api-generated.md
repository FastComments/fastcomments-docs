## Παράμετροι

| Όνομα | Τύπος | Απαιτείται | Περιγραφή |
|------|------|----------|-------------|
| tenant_id | String | Ναι |  |
| id | String | Ναι |  |

## Απάντηση

Επιστρέφει: [`GetModeratorResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_moderator_response.rs)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα get_moderator'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let params = GetModeratorParams {
    tenant_id: "acme-corp-tenant".to_string(),
    id: "moderator-123456".to_string(),
};

let moderator_response = get_moderator(&configuration, params).await?;

if let Some(status) = moderator_response.status {
    if status == "success" {
        println!(
            "Fetched moderator: {:?}",
            moderator_response.moderator
        );
    }
}
[inline-code-end]
Identifie les identifiants utilisés : le tenant auquel ils appartiennent et, pour les jetons OAuth, l'utilisateur qui les a autorisés.
Les intégrations utilisent cela pour tester une connexion et l'étiqueter.

## Paramètres

| Nom | Type | Requis | Description |
|------|------|----------|-------------|
| tenant_id | String | Oui |  |

## Réponse

Renvoie : [`GetMeResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_me_response.rs)

## Exemple

[inline-code-attrs-start title = 'Exemple get_me'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async fn demo() -> Result<(), Error> {
    let params = GetMeParams {
        tenant_id: String::from("acme-corp-tenant"),
    };

    let me_response: GetMeResponse = get_me(&configuration, params).await?;

    println!("{:?}", me_response);

    Ok(())
}
[inline-code-end]
Identifiziert die verwendete Anmeldeinformation: den Mandanten, zu dem sie gehört, und bei OAuth-Tokens den Benutzer, der sie autorisiert hat.
Integrationen verwenden dies, um eine Verbindung zu testen und zu beschriften.

## Parameter

| Name | Typ | Erforderlich | Beschreibung |
|------|------|----------|-------------|
| tenant_id | String | Ja |  |

## Antwort

Gibt zurück: [`GetMeResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_me_response.rs)

## Beispiel

[inline-code-attrs-start title = 'get_me Beispiel'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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
Identyfikuje używane poświadczenie: dzierżawcę, do którego należy, a w przypadku tokenów OAuth — użytkownika, który je autoryzował.
Integracje używają tego do przetestowania połączenia i nadania mu etykiety.

## Parametry

| Nazwa | Typ | Wymagane | Opis |
|------|------|----------|-------------|
| tenant_id | String | Tak |  |

## Odpowiedź

Zwraca: [`GetMeResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_me_response.rs)

## Przykład

[inline-code-attrs-start title = 'Przykład get_me'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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
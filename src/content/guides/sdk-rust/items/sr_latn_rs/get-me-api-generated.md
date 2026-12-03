Identifikuje korišćene akreditive: tenant-u kojoj pripada i, za OAuth tokene, korisnika koji ih je autorizovao.
Integracije ovo koriste za testiranje konekcije i njeno označavanje.

## Parametri

| Naziv | Tip | Obavezno | Opis |
|------|------|----------|-------------|
| tenant_id | String | Da |  |

## Odgovor

Vraća: [`GetMeResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_me_response.rs)

## Primer

[inline-code-attrs-start title = 'get_me Primer'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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
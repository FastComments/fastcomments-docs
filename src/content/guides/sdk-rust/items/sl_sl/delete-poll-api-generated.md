Odstrani anketo iz njenega komentarja, skupaj z vsemi oddanimi glasovi. Sam komentar ostane nespremenjen.

## Parametri

| Ime | Vrsta | Obvezno | Opis |
|------|------|----------|-------------|
| tenant_id | String | Da |  |
| comment_id | String | Da |  |

## Odgovor

Vrne: [`ApiEmptyResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/api_empty_response.rs)

## Primer

[inline-code-attrs-start title = 'Primer delete_poll'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let params = DeletePollParams {
    tenant_id: String::from("acme-corp-tenant"),
    comment_id: String::from("comment_a83f2b9c-4d1e-4f6a-8b2c-9e7d1f5a3c8b"),
};

let result = delete_poll(&configuration, params).await?;
[inline-code-end]
Identifica a credencial em uso: o tenant ao qual pertence e, no caso de tokens OAuth, o usuário que a autorizou.
As integrações usam isso para testar uma conexão e rotulá-la.

## Parâmetros

| Nome | Tipo | Obrigatório | Descrição |
|------|------|----------|-------------|
| tenant_id | String | Sim |  |

## Resposta

Retorna: [`GetMeResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_me_response.rs)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de get_me'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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
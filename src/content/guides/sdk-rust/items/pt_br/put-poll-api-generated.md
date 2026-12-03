Anexa uma enquete a um comentário ou define o estado completo da enquete que ele já possui.

As opções são correspondidas por id: uma opção enviada com o id de uma opção existente mantém seus votos (e assume a
nova etiqueta e posição), uma opção enviada sem id é adicionada, e as opções existentes omitidas da lista
são removidas junto com os votos nelas registrados.

Não manter nenhum id de opção existente em uma enquete que possui votos exclui todos eles, por isso é necessário replaceVotes=true.

## Parâmetros

| Nome | Tipo | Obrigatório | Descrição |
|------|------|----------|-------------|
| tenant_id | String | Sim |  |
| comment_id | String | Sim |  |
| comment_poll_put_input | models::CommentPollPutInput | Sim |  |
| replace_votes | bool | Não |  |

## Resposta

Retorna: [`SavePollResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/save_poll_response.rs)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de put_poll'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let params = PutPollParams {
    tenant_id: "acme-corp-tenant".to_string(),
    comment_id: "comment-8f3a2b1c".to_string(),
    comment_poll_put_input: models::CommentPollPutInput {
        question: Some("Which feature should we build next?".to_string()),
        options: Some(vec![
            models::CommentPollOptionInput {
                label: Some("Dark mode".to_string()),
                order: Some(1),
            },
            models::CommentPollOptionInput {
                label: Some("Mobile app".to_string()),
                order: Some(2),
            },
        ]),
        ..Default::default()
    },
    replace_votes: Some(true),
};

let response: SavePollResponse = put_poll(&configuration, params).await?;
println!("Saved poll with status: {:?}", response.status);
[inline-code-end]
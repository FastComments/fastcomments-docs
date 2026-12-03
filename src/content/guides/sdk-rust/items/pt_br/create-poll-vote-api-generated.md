Registra um voto em uma enquete ou move um voto existente para uma opção diferente. Um eleitor tem no máximo um voto por
enquete, então chamar isso novamente para o mesmo eleitor move o voto dele em vez de adicionar outro.

Isso obedece às configurações de enquete do site: se a votação estiver definida apenas para usuários logados, um voto com apenas um
anonUserId é rejeitado, e votos anônimos têm limite de taxa por IP por enquete.

## Parâmetros

| Nome | Tipo | Obrigatório | Descrição |
|------|------|----------|-------------|
| tenant_id | String | Sim |  |
| create_poll_vote_body | models::CreatePollVoteBody | Sim |  |

## Resposta

Retorna: [`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_poll_vote_response.rs)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de create_poll_vote'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let params = CreatePollVoteParams {
    tenant_id: "acme-corp-tenant".to_string(),
    create_poll_vote_body: models::CreatePollVoteBody {
        poll_id: "poll_8f2b7c9d".to_string(),
        option_id: "option_blue_theme".to_string(),
        comment_id: Some("comment_1a2b3c4d".to_string()),
        url: Some("news/article".to_string()),
        user_id: Some("user_9d8e7f".to_string()),
    },
};

let response = create_poll_vote(&configuration, params).await?;
println!("Vote recorded: {:?}", response);
[inline-code-end]
Enregistrez un vote sur un sondage, ou déplacez un vote existant vers une autre option. Un votant a au plus un vote par
sondage, donc appeler cette fonction à nouveau pour le même votant déplace son vote plutôt que d'en ajouter un.

Ceci respecte les paramètres de sondage du site : si le vote est réservé aux utilisateurs connectés, un vote avec
seulement un anonUserId est rejeté, et les votes anonymes sont limités en débit par IP et par sondage.

## Paramètres

| Nom | Type | Requis | Description |
|------|------|----------|-------------|
| tenant_id | String | Oui |  |
| create_poll_vote_body | models::CreatePollVoteBody | Oui |  |

## Réponse

Retourne : [`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_poll_vote_response.rs)

## Exemple

[inline-code-attrs-start title = 'Exemple create_poll_vote'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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
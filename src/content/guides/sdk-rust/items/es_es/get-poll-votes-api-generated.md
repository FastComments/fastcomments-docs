Los votos individuales detrás de los totales de una encuesta, del más antiguo al más reciente.

Una encuesta pertenece a un comentario, por lo que los votos siempre se leen de una encuesta a la vez - commentId es obligatorio. Esto
mantiene cada consulta en los índices que la colección ya tiene.

Respeta la privacidad de la encuesta: los votos de una encuesta anónima no se pueden leer (poll-anonymous), ni aquí ni por id.

## Parámetros

| Nombre | Tipo | Obligatorio | Descripción |
|--------|------|-------------|-------------|
| tenant_id | String | Sí |  |
| comment_id | String | Sí |  |
| voter_id | String | No |  |
| option_id | String | No |  |
| skip | i32 | No |  |

## Respuesta

Devuelve: [`GetPollVotesResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_poll_votes_response.rs)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de get_poll_votes'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let params = GetPollVotesParams {
    tenant_id: "acme-corp-tenant".to_string(),
    comment_id: "comment_8f3a92b1".to_string(),
    voter_id: Some("user_4d7e21c9".to_string()),
    option_id: None,
    skip: Some(0),
};

let response: GetPollVotesResponse = get_poll_votes(&configuration, params).await?;

if response.status == "success" {
    for vote in response.votes {
        println!("Voter {} chose option {}", vote.voter_id, vote.option_id);
    }
}
[inline-code-end]
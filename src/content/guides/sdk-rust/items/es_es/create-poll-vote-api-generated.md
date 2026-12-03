Registra un voto en una encuesta, o mueve uno existente a una opción diferente. Un votante tiene como máximo un voto por
encuesta, por lo que llamar a esto de nuevo para el mismo votante mueve su voto en lugar de añadir uno.

Esto respeta la configuración de encuestas del sitio: si la votación está configurada solo para usuarios conectados, un voto con solo un
anonUserId es rechazado, y los votos anónimos tienen límite de frecuencia por IP por encuesta.

## Parámetros

| Nombre | Tipo | Requerido | Descripción |
|------|------|----------|-------------|
| tenant_id | String | Sí |  |
| create_poll_vote_body | models::CreatePollVoteBody | Sí |  |

## Respuesta

Devuelve: [`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_poll_vote_response.rs)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de create_poll_vote'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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
[api-resource-header-start name = 'PollVote'; route = 'GET /api/v1/poll-votes'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Lista los votos individuales que componen los recuentos de una encuesta, del más antiguo al más reciente. Un crédito por cada 100 votos devueltos.

Una encuesta pertenece a un comentario, por lo que los votos se leen una encuesta a la vez y `commentId` es obligatorio. Puedes acotar más la búsqueda
con `voterId` para comprobar cómo votó una persona, o con `optionId` para listar a todos los que eligieron una opción determinada.

Se devuelven como máximo 1000 votos por llamada. Usa `skip` para paginar a través de más resultados.

Se respeta la configuración de `privacy` de la encuesta: los votos de una encuesta anónima no pueden leerse y la solicitud falla
con `poll-anonymous`. Consulta la estructura `PollVote` para más detalles.

[inline-code-attrs-start title = 'Ejemplo de cURL para PollVotes Get'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/poll-votes?tenantId=demo&API_KEY=DEMO_API_SECRET&commentId=comment-id'
[inline-code-end]

[inline-code-attrs-start title = 'Estructura de la solicitud PollVotes Get'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PollVotesGetQueryParams {
    tenantId: string
    API_KEY: string
    commentId: string
    voterId?: string
    optionId?: string
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'Estructura de la respuesta PollVotes Get'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PollVotesGetResponse {
    status: 'success' | 'failed'
    /** Incluido en caso de fallo. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-comment-id' | 'poll-not-found' | 'poll-anonymous'
    /** Incluido en caso de fallo. **/
    reason?: string
    pollVotes: PollVote[]
}
[inline-code-end]

### Contar votos por opción

No tienes que sumarlos para obtener los resultados: la encuesta lleva sus propios recuentos. Lee la encuesta con
`GET /api/v1/polls/:commentId` en su lugar, y usa esta API cuando necesites saber quién votó.

### Todas las encuestas de una página

No existe un listado de votos a nivel de página. Para generar informes sobre una página completa, obtén sus comentarios con
`GET /api/v1/comments`, que devuelve la encuesta de cada comentario y sus recuentos, y luego lee los votos de las
encuestas que te interesen.
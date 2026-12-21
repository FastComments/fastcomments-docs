[api-resource-header-start name = 'Page'; route = 'GET /api/v1/pages'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Attualmente puoi recuperare solo tutte le pagine (o una singola pagina tramite `/by-url-id`) associate al tuo account. Se desideri una ricerca più granulare, [contattaci](https://fastcomments.com/auth/my-account/help).

Il costo è basato sul numero di pagine restituite, con un costo di `1 credito ogni 1000` pagine restituite, con un minimo di `1`.

Questo endpoint restituisce ogni pagina in un'unica risposta, senza paginazione. Se hai bisogno dei conteggi dei commenti per molte pagine, ad esempio per mostrarli in un elenco di articoli, usa invece
[l'endpoint per il conteggio dei commenti in blocco](/guide-comment-count-widgets.html#comment-count-apis): restituisce i conteggi per un massimo di 2.000 valori `urlId` in una sola chiamata e non utilizza crediti API.

[inline-code-attrs-start title = 'Esempio cURL per Pages'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/pages?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Struttura della Richiesta Pages'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesRequestQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Struttura della Risposta Pages'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesResponse {
    status: 'success' | 'failed'
    /** Incluso in caso di errore. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Incluso in caso di errore. **/
    reason?: string
    pages: Page[]
}
[inline-code-end]

#### Suggerimento Utile

L'API `Comment` richiede un `urlId`. Puoi chiamare prima l'API `Pages`, per vedere come appaiono i valori `urlId` disponibili per te.
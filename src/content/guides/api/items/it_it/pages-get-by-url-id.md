[api-resource-header-start name = 'Page'; route = 'GET /api/v1/pages/by-url-id'; creditsCost = 1; api-resource-header-end]

Le singole pagine possono essere recuperate tramite il loro `urlId` corrispondente. Questo può essere utile per cercare titoli di pagina o conteggi dei commenti.

Per ottenere i conteggi dei commenti per più pagine contemporaneamente, usa l'[endpoint bulk per il conteggio dei commenti](/guide-comment-count-widgets.html#comment-count-apis), che accetta fino a 2.000 valori `urlId` in una sola chiamata.

[inline-code-attrs-start title = 'Esempio cURL di Page by URL ID'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/pages/by-url-id?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=example-id-or-url'
[inline-code-end]

[inline-code-attrs-start title = 'Struttura della Richiesta Page By URL ID'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Struttura della Risposta Page by URL ID'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesResponse {
    status: 'success' | 'failed'
    /** Incluso in caso di errore. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id'
    /** Incluso in caso di errore. **/
    reason?: string
    page?: Page[] | null
}
[inline-code-end]

#### Suggerimento Utile

Ricorda di eseguire l'URI Encoding di valori come `urlId`.
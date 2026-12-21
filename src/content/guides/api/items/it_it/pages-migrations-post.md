[api-resource-header-start name = 'Page Migrations'; route = 'POST /api/v1/pages/migrations'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Questa rotta sposta i commenti e le pagine da un `urlId` o dominio a un altro, come lo [strumento di migrazione dei domini](/guide-migrations.html#migrating-domains) nella dashboard. È possibile inviare fino a 100 migrazioni per richiesta. Vengono eseguite nell'ordine fornito, quindi da `a` a `b` seguita da `b` a `c` funziona.

Ogni migrazione ha un `type`:

- `urlId` sposta la pagina il cui `urlId` corrisponde esattamente a `from`. `post-1` non corrisponde a `post-10`.
- `domain` trova e sostituisce `from` all'interno di ogni `urlId` e `url`, e aggiorna il `domain` di ogni commento. Entrambi i valori devono essere un dominio, come `old.example.com`.

Commenti, la pagina, le reazioni della pagina, i voti, le notifiche e le sottoscrizioni vengono tutti spostati. Se esiste già una pagina su `to`, le due pagine vengono unite.

La migrazione viene eseguita come un job batch. La risposta contiene un `batchJobId`. Interroga [`GET /api/v1/batch-jobs/:id`](#batch-job-get-by-id) per seguirne l'avanzamento. Una volta completato, il job contiene un risultato per ogni migrazione e un `undoId` che puoi passare a [`POST /api/v1/pages/migrations/:undoId/undo`](#pages-migrations-undo-post) entro 90 giorni.

La richiesta viene validata prima che qualsiasi cosa venga messa in coda. Se una qualsiasi migrazione non è valida, l'intera richiesta fallisce con un `422` e non viene eseguito nulla.

Mettere in coda una migrazione non costa nulla. Al termine del job, il costo è di `1` credito per ogni `1000` commenti spostati, con un minimo di `1`.

[inline-code-attrs-start title = 'Esempio cURL di Page Migrations'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/pages/migrations?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
	"migrations": [
		{"from": "old-post-id", "to": "new-post-id", "type": "urlId"},
		{"from": "old.example.com", "to": "new.example.com", "type": "domain"}
	]
}'
[inline-code-end]

[inline-code-attrs-start title = 'Struttura della richiesta di Page Migrations'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PageMigrationsQueryParams {
    tenantId: string
    API_KEY: string
}

interface PageMigrationsBody {
    /** Vengono eseguite nell'ordine fornito. Al massimo 100. **/
    migrations: PageMigration[]
}

interface PageMigration {
    /** Al massimo 1000 caratteri. Gli spazi bianchi iniziali e finali vengono rimossi. **/
    from: string
    /** Deve essere diverso da "from". Al massimo 1000 caratteri. **/
    to: string
    /** "urlId" corrisponde solo all'urlId esatto. "domain" trova e sostituisce il valore all'interno di ogni urlId e url. **/
    type: 'urlId' | 'domain'
}
[inline-code-end]

[inline-code-attrs-start title = 'Struttura della risposta di Page Migrations'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PageMigrationsResponse {
    status: 'success' | 'failed'
    /** Incluso in caso di fallimento. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-migrations' | 'too-many-migrations' | 'invalid-migration' | 'internal'
    /** Incluso in caso di fallimento. Per invalid-migration, indica l'indice della prima migrazione non valida. **/
    reason?: string
    /** Passare a GET /api/v1/batch-jobs/:id per l'avanzamento e il risultato. **/
    batchJobId?: string
}
[inline-code-end]

#### Note

- I job per un singolo tenant vengono eseguiti uno alla volta, dal più vecchio. Una seconda migrazione attende il completamento della prima.
- `PATCH /api/v1/pages/:id` con un nuovo `urlId` modifica solo la pagina, non i suoi commenti. Usa questa rotta per spostare i commenti di una pagina.
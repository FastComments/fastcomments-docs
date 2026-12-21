[api-resource-header-start name = 'AuditLog'; route = 'GET /api/v1/audit-logs'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Questa API utilizza la paginazione, fornita dai parametri `skip`, `limit`, `before` e `after`. Gli AuditLogs vengono restituiti in pagine di `1000` per impostazione predefinita, fino a un `limit` massimo di `10000`, ordinati per `when` e `id`. Le pagine sono grandi perché questo endpoint viene in genere utilizzato per esportare lo storico piuttosto che per sfogliarlo in modo interattivo.

Ogni `100` log restituiti ha un costo di `1` credito.

Per impostazione predefinita, riceverai un elenco con **gli elementi più recenti per primi**. In questo modo, puoi eseguire il polling partendo da `skip=0`, paginando finché non trovi l'ultimo record che hai consumato.

In alternativa, puoi ordinare dal più vecchio al più recente, e paginare finché non ci sono più record.

L'ordinamento può essere effettuato impostando `order` su `ASC` o `DESC`. Il valore predefinito è `DESC`.

L'interrogazione per data è possibile tramite `before` e `after` come timestamp con millisecondi. `before` e `after` NON sono inclusivi, e ciascuno può essere utilizzato autonomamente.

## Trovare cosa è successo a una persona

Ogni evento registra chi lo ha eseguito (`username`, `userId`, `ip`) e, separatamente, su cosa è stato eseguito. `targetLabel` è un'etichetta leggibile dall'utente per quell'oggetto, ad esempio `jsmith (jsmith@example.com)`, e `targetId` è il suo id. Usa `target` per una corrispondenza di sottostringa senza distinzione tra maiuscole e minuscole sull'etichetta quando conosci il nome o l'email di una persona ma non il suo id.

Le eliminazioni acquisiscono l'etichetta al momento dell'evento, quindi un utente o un moderatore rimosso può comunque essere identificato dopo che il record sottostante è stato eliminato.

## Tenant gestiti

Se il tuo tenant gestisce altri tenant, imposta `includeManagedTenants=true` per restituire gli eventi del tuo tenant e di ogni tenant che gestisce in un'unica risposta. Il `tenantId` di ogni log restituito ti indica da quale tenant proviene.

[inline-code-attrs-start title = 'Esempio cURL di AuditLog'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/audit-logs?tenantId=demo&API_KEY=DEMO_API_SECRET&skip=0&order=ASC&before=123&after=456'
[inline-code-end]

[inline-code-attrs-start title = 'Struttura della richiesta AuditLog'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface AuditLogsRequestQueryParams {
    tenantId: string
    API_KEY: string
    order?: 'ASC' | 'DESC'
    /** Max 10000. Defaults to 1000. **/
    limit?: number
    skip?: number
    before?: number
    after?: number
    /** Only events performed by this username. **/
    username?: string
    /** Only events from this IP address. **/
    ip?: string
    /** Only events of this type. **/
    crudType?: 'c' | 'r' | 'u' | 'd' | 'login'
    /** Only events for this resource, e.g. User or Moderator. **/
    resourceName?: string
    /** Only events whose affected object has this id. **/
    targetId?: string
    /** Case-insensitive substring match on the affected object's label. **/
    target?: string
    /** Also return events from tenants this tenant manages. **/
    includeManagedTenants?: boolean
}
[inline-code-end]

[inline-code-attrs-start title = 'Struttura della risposta AuditLog'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface AuditLogsResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'invalid-limit' | 'invalid-skip'
    /** Included on failure. **/
    reason?: string
    /** The logs! **/
    auditLogs: AuditLog[]
}
[inline-code-end]
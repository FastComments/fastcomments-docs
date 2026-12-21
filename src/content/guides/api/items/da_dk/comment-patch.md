[api-resource-header-start name = 'Comment'; route = 'PATCH /api/v1/comments/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Dette API-endpoint giver mulighed for at opdatere en enkelt kommentar.

Bemærkninger:

- Dette API kan opdatere kommentar-widget'en "live", hvis ønsket (dette øger den grundlæggende `creditsCost` fra `1` til `2`).
  - Dette kan gøre migrering af kommentarer mellem sider "live" (ved at ændre `urlId`).
  - Migreringer koster yderligere `2` credits, da siderne præberegnes, og dette er CPU-intensivt.
- I modsætning til create-API'et vil dette API IKKE automatisk oprette brugerobjekter i vores system, hvis en e-mail angives.
- Kommentarer, der opdateres via dette API, kan stadig kontrolleres for spam, hvis ønsket.
- Konfiguration såsom maksimal kommentarlængde, hvis den er konfigureret via admin-siden Customization Rule, vil gælde her.
- For at tillade brugere at opdatere deres kommentartekst kan du blot angive `comment` i request-body'en. Vi genererer den resulterende `commentHTML`.
  - Hvis du definerer både `comment` og `commentHTML`, genererer vi ikke automatisk HTML'en.
  - Hvis brugeren tilføjer mentions eller hashtags i deres nye tekst, vil det stadig blive behandlet som i `POST`-API'et.
- Når du opdaterer `commenterEmail` på en kommentar, er det bedst også at angive `userId`. Ellers skal du sikre dig, at brugeren med denne e-mail tilhører din tenant, ellers vil requesten fejle.
- Hvis målkommentaren er låst (`isLocked: true`), afvises requesten med `code: 'locked'`. Lås kommentaren op først, opdater den, og lås den derefter igen, hvis ønsket.


[inline-code-attrs-start title = 'Minimum Comment PATCH cURL Eksempel'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/comments/some-comment-id?tenantId=demo&API_KEY=DEMO_API_SECRET&isLive=true' \
  --header 'Content-Type: application/json' \
  --data '{
	"comment": "some-new-comment-text"
}'
[inline-code-end]

[inline-code-attrs-start title = 'Comment PATCH Request Struktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface CommentPatchQueryParams {
    tenantId: string
    API_KEY: string
	/** The user doing the update. If desired can be used to check that they can edit the comment.  **/
    contextUserId?: string
	/** Should we check if the new comment looks like spam?  **/
    doSpamCheck?: 'true' | 'false'
	/** Whether the comment should appear "live" to users viewing instances of the comment widget with the same urlId. NOTE: Doubles credit cost from 1 to 2. **/
    isLive?: 'true' | 'false'
}
[inline-code-end]

[inline-code-attrs-start title = 'Comment PATCH Response Struktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface CommentPatchResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id' | 'empty-comment' | 'comment-too-big' | 'hash-tags-readonly' | 'mentions-readonly' | 'invalid-user' | 'unauthorized' | 'invalid-date' | 'invalid-name' | 'invalid-name-is-email' | 'banned' | 'invalid-email' | 'invalid-input' | 'missing-id' | 'not-found' | 'locked'
    /** Included on failure. **/
    reason?: string
}
[inline-code-end]
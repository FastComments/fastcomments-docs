[api-resource-header-start name = 'Comment'; route = 'PATCH /api/v1/comments/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Dit API-endpoint biedt de mogelijkheid om een enkele reactie bij te werken.

Opmerkingen:

- Deze API kan de reactie-widget "live" bijwerken indien gewenst (dit verhoogt de basis-`creditsCost` van `1` naar `2`).
  - Dit kan het migreren van reacties tussen pagina's "live" maken (door `urlId` te wijzigen).
  - Migraties kosten een extra `2` credits, omdat pagina's vooraf worden berekend en dit CPU-intensief is.
- In tegenstelling tot de create-API zal deze API NIET automatisch gebruikersobjecten in ons systeem aanmaken als er een e-mailadres wordt opgegeven.
- Reacties die via deze API worden bijgewerkt, kunnen indien gewenst nog steeds op spam worden gecontroleerd.
- Configuratie zoals de maximale reactielengte, indien geconfigureerd via de Customization Rule-beheerpagina, is hier ook van toepassing.
- Om gebruikers hun reactietekst te laten bijwerken, kun je simpelweg `comment` in de request body opgeven. Wij genereren de resulterende `commentHTML`.
  - Als je zowel `comment` als `commentHTML` opgeeft, genereren wij de HTML niet automatisch.
  - Als de gebruiker vermeldingen of hashtags in zijn nieuwe tekst toevoegt, wordt dit nog steeds verwerkt zoals bij de `POST`-API.
- Bij het bijwerken van `commenterEmail` van een reactie is het het beste om ook `userId` op te geven. Anders moet je ervoor zorgen dat de gebruiker met dit e-mailadres bij jouw tenant hoort, anders mislukt de request.
- Als de doelreactie is vergrendeld (`isLocked: true`), wordt de request afgewezen met `code: 'locked''. Ontgrendel eerst de reactie, werk deze bij en vergrendel deze indien gewenst opnieuw.


[inline-code-attrs-start title = 'Minimaal Comment PATCH cURL Voorbeeld'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/comments/some-comment-id?tenantId=demo&API_KEY=DEMO_API_SECRET&isLive=true' \
  --header 'Content-Type: application/json' \
  --data '{
	"comment": "some-new-comment-text"
}'
[inline-code-end]

[inline-code-attrs-start title = 'Comment PATCH Request Structuur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface CommentPatchQueryParams {
    tenantId: string
    API_KEY: string
	/** De gebruiker die de update uitvoert. Kan indien gewenst worden gebruikt om te controleren of deze de reactie mag bewerken.  **/
    contextUserId?: string
	/** Moeten we controleren of de nieuwe reactie eruitziet als spam?  **/
    doSpamCheck?: 'true' | 'false'
	/** Of de reactie "live" zichtbaar moet zijn voor gebruikers die instanties van de reactie-widget met dezelfde urlId bekijken. LET OP: Verdubbelt de creditkosten van 1 naar 2. **/
    isLive?: 'true' | 'false'
}
[inline-code-end]

[inline-code-attrs-start title = 'Comment PATCH Response Structuur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface CommentPatchResponse {
    status: 'success' | 'failed'
    /** Inbegrepen bij mislukking. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id' | 'empty-comment' | 'comment-too-big' | 'hash-tags-readonly' | 'mentions-readonly' | 'invalid-user' | 'unauthorized' | 'invalid-date' | 'invalid-name' | 'invalid-name-is-email' | 'banned' | 'invalid-email' | 'invalid-input' | 'missing-id' | 'not-found' | 'locked'
    /** Inbegrepen bij mislukking. **/
    reason?: string
}
[inline-code-end]
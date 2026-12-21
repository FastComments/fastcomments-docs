[api-resource-header-start name = 'Comment'; route = 'POST /api/v1/comments'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Dit API-endpoint biedt de mogelijkheid om reacties aan te maken.

Veelvoorkomende use cases zijn aangepaste UI's, integraties of imports.

Opmerkingen:

- Deze API kan de comment widget desgewenst "live" bijwerken (dit verhoogt `creditsCost` van `1` naar `2`).
- Deze API maakt automatisch gebruikersobjecten aan in ons systeem als er een e-mailadres wordt meegegeven.
- Wanneer je twee reacties probeert op te slaan met verschillende e-mailadressen, maar dezelfde gebruikersnaam, resulteert dit in een foutmelding voor de tweede reactie.
- Als je `parentId` opgeeft en een onderliggende reactie heeft `notificationSentForParent` op false, **versturen wij notificaties voor de bovenliggende reactie**. Dit gebeurt elk uur (we bundelen de notificaties om het aantal verstuurde e-mails te verminderen).
- Als je welkomste-mails wilt versturen bij het aanmaken van gebruikers, of verificatie-e-mails voor reacties, zet dan `sendEmails` op `true` in de query parameters.
- Reacties die via deze API worden aangemaakt, verschijnen in de Analytics- en Moderatie-pagina's van de admin app.
- "scheldwoorden" worden nog steeds gemaskeerd in de namen van reageerders en de reactietekst als deze instelling is ingeschakeld.
- Reacties die via deze API worden aangemaakt, kunnen desgewenst alsnog op spam worden gecontroleerd.
- Configuratie zoals de maximale reactielengte, indien geconfigureerd via de Customization Rule admin-pagina, is hier ook van toepassing.

De minimale gegevens die nodig zijn om een reactie in te dienen die in de comment widget verschijnt, zijn als volgt:

[inline-code-attrs-start title = 'Minimale reactie POST cURL-voorbeeld'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&API_KEY=DEMO_API_SECRET&isLive=true' \
  --header 'Content-Type: application/json' \
  --data '{
	"approved": true,
	"comment": "some-comment",
	"commenterName": "some-commenter-name",
	"date": 1622644382148,
	"urlId": "some-place",
	"url": "https://exmaple.com/some-page",
	"verified": true
}'
[inline-code-end]

Een realistischere aanvraag kan er als volgt uitzien:

[inline-code-attrs-start title = 'Reactie POST cURL-voorbeeld'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&API_KEY=DEMO_API_SECRET&isLive=true&doSpamCheck=true' \
  --header 'Content-Type: application/json' \
  --data '{
	"approved": true,
	"avatarSrc": "https://static.fastcomments.com/1605337537848-DSC_0841.JPG",
	"comment": "some-comment",
	"commenterName": "some-commenter-name",
	"commenterEmail": "fordperfect@spaceship.com",
	"date": 1622644382148,
	"isSpam": false,
	"locale": "en_us",
	"notificationSentForParent": true,
	"notificationSentForParentTenant": true,
	"reviewed": true,
	"urlId": "some-place",
	"url": "https://exmaple.com/some-page",
	"verified": true,
	"votes": 1,
	"votesUp": 2,
	"votesDown": 1,
	"ip": "123.456.789.000"
}'
[inline-code-end]

[inline-code-attrs-start title = 'Structuur van reactie POST-aanvraag'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface CommentPostQueryParams {
    tenantId: string
    API_KEY: string
    doSpamCheck?: 'true' | 'false'
	/** Whether the comment should appear "live" to users viewing instances of the comment widget with the same urlId. NOTE: Doubles credit cost from 1 to 2. **/
    isLive?: 'true' | 'false'
    sendEmails?: 'true' | 'false'
    populateNotifications?: 'true' | 'false'
}
[inline-code-end]

[inline-code-attrs-start title = 'Structuur van reactie POST-antwoord'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface CommentPostResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id' | 'empty-comment' | 'comment-too-big' | 'hash-tags-readonly' | 'mentions-readonly' | 'invalid-user' | 'unauthorized' | 'invalid-date' | 'invalid-name' | 'invalid-name-is-email' | 'banned' | 'invalid-email';
    /** Included on failure. **/
    reason?: string
    /** The created comment. **/
    comment?: Comment
    /** The associated user, which may or may not have already existed. **/
    user?: User
}
[inline-code-end]
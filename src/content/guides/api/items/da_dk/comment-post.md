[api-resource-header-start name = 'Comment'; route = 'POST /api/v1/comments'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Dette API-endpoint giver mulighed for at oprette kommentarer.

Almindelige anvendelsesområder er brugerdefinerede UI'er, integrationer eller importer.

Bemærkninger:

- Dette API kan opdatere kommentar-widgetten "live", hvis ønsket (dette øger `creditsCost` fra `1` til `2`).
- Dette API opretter automatisk brugerobjekter i vores system, hvis e-mail er angivet.
- Forsøg på at gemme to kommentarer med forskellige e-mails, men samme brugernavn, vil resultere i en fejl for den anden kommentar.
- Hvis du angiver `parentId`, og en underkommentar har `notificationSentForParent` som false, **vil vi sende notifikationer for forældrekommentaren**. Dette gøres hver time (vi samler notifikationerne for at reducere antallet af sendte e-mails).
- Hvis du vil sende velkomst-e-mails ved oprettelse af brugere, eller e-mails til kommentarverifikation, skal du sætte `sendEmails` til `true` i query-parametrene.
- Kommentarer oprettet via dette API vises på Analytics- og Moderation-siderne i admin-appen.
- "dårlige ord" maskeres stadig i kommentatornavne og kommentartekst, hvis indstillingen er slået til.
- Kommentarer oprettet via dette API kan stadig tjekkes for spam, hvis ønsket.
- Konfiguration såsom maksimal kommentarlængde, hvis konfigureret via Customization Rule-adminsiden, gælder også her.

Det minimale datasæt, der kræves for at indsende en kommentar, som vises i kommentar-widgetten, er som følger:

[inline-code-attrs-start title = 'Minimalt kommentar-POST cURL-eksempel'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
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

En mere realistisk forespørgsel kan se ud som følger:

[inline-code-attrs-start title = 'Kommentar-POST cURL-eksempel'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Kommentar-POST forespørgselsstruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Kommentar-POST svarstruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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
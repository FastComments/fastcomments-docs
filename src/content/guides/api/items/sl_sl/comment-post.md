[api-resource-header-start name = 'Comment'; route = 'POST /api/v1/comments'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Ta API endpoint omogoča ustvarjanje komentarjev.

Pogosti primeri uporabe so prilagojeni uporabniški vmesniki, integracije ali uvozi.

Opombe:

- Ta API lahko po želji posodobi komentarje v pripomočku "v živo" (to poveča `creditsCost` iz `1` na `2`).
- Ta API bo samodejno ustvaril uporabniške objekte v našem sistemu, če je podan e-poštni naslov.
- Poskus shranjevanja dveh komentarjev z različnimi e-poštnimi naslovi, a istim uporabniškim imenom, bo povzročil napako pri drugem komentarju.
- Če podate `parentId` in ima podrejeni komentar `notificationSentForParent` nastavljeno na false, **bomo poslali obvestila za nadrejeni komentar**. To se izvede vsako uro (obvestila združimo v pakete, da zmanjšamo število poslanih e-poštnih sporočil).
- Če želite pri ustvarjanju uporabnikov poslati dobrodošlice ali e-poštna sporočila za potrditev komentarjev, nastavite `sendEmails` na `true` v parametrih poizvedbe.
- Komentarji, ustvarjeni prek tega API-ja, se bodo prikazali na straneh Analytics in Moderation v administracijski aplikaciji.
- "slabe besede" so še vedno maskirane v imenih komentatorjev in besedilu komentarjev, če je ta nastavitev vklopljena.
- Komentarji, ustvarjeni prek tega API-ja, se lahko po želji še vedno preverijo za vsiljeno pošto.
- Konfiguracija, kot je največja dolžina komentarja, če je nastavljena prek administracijske strani Customization Rule, se bo uporabila tudi tukaj.

Najmanjši podatki, potrebni za oddajo, ki se bodo prikazali v pripomočku za komentarje, so naslednji:

[inline-code-attrs-start title = 'Primer minimalne POST zahteve za komentar s cURL'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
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

Bolj realistična zahteva je lahko videti takole:

[inline-code-attrs-start title = 'Primer POST zahteve za komentar s cURL'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Struktura POST zahteve za komentar'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface CommentPostQueryParams {
    tenantId: string
    API_KEY: string
    doSpamCheck?: 'true' | 'false'
	/** Ali naj se komentar prikaže "v živo" uporabnikom, ki si ogledujejo primerke pripomočka za komentarje z istim urlId. OPOMBA: Podvoji stroške kreditov iz 1 na 2. **/
    isLive?: 'true' | 'false'
    sendEmails?: 'true' | 'false'
    populateNotifications?: 'true' | 'false'
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura odgovora na POST zahtevo za komentar'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface CommentPostResponse {
    status: 'success' | 'failed'
    /** Vključeno ob napaki. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id' | 'empty-comment' | 'comment-too-big' | 'hash-tags-readonly' | 'mentions-readonly' | 'invalid-user' | 'unauthorized' | 'invalid-date' | 'invalid-name' | 'invalid-name-is-email' | 'banned' | 'invalid-email';
    /** Vključeno ob napaki. **/
    reason?: string
    /** Ustvarjeni komentar. **/
    comment?: Comment
    /** Povezani uporabnik, ki je morda že obstajal ali ne. **/
    user?: User
}
[inline-code-end]
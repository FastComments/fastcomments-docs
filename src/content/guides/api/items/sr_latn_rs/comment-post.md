[api-resource-header-start name = 'Comment'; route = 'POST /api/v1/comments'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Ovaj API endpoint omogućava kreiranje komentara.

Uobičajeni slučajevi upotrebe su prilagođeni UI-jevi, integracije ili importi.

Napomene:

- Ovaj API može ažurirati comment widget "uživo" ako je potrebno (ovo povećava `creditsCost` sa `1` na `2`).
- Ovaj API će automatski kreirati korisničke objekte u našem sistemu ako je email prosleđen.
- Pokušaj čuvanja dva komentara sa različitim email adresama, ali istim korisničkim imenom, rezultovaće greškom za drugi komentar.
- Ako navodite `parentId`, a child komentar ima `notificationSentForParent` postavljeno na false, **poslaćemo notifikacije za parent komentar**. Ovo se radi na svaki sat (grupišemo notifikacije zajedno da bismo smanjili broj poslatih emailova).
- Ako želite da šaljete welcome emailove prilikom kreiranja korisnika, ili emailove za verifikaciju komentara, postavite `sendEmails` na `true` u query parametrima.
- Komentari kreirani putem ovog API-ja prikazivaće se na stranicama Analytics i Moderation u admin aplikaciji.
- "loše reči" i dalje bivaju maskirane u imenima komentatora i tekstu komentara ako je ta opcija uključena.
- Komentari kreirani putem ovog API-ja mogu, po želji, i dalje biti proveravani na spam.
- Konfiguracija poput maksimalne dužine komentara, ako je podešena preko Customization Rule admin stranice, primenjivaće se i ovde.

Minimalni podaci potrebni za slanje koji će se prikazati u comment widgetu su sledeći:

[inline-code-attrs-start title = 'Primer minimalnog Comment POST cURL zahteva'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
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

Realniji zahtev može izgledati ovako:

[inline-code-attrs-start title = 'Primer Comment POST cURL zahteva'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Struktura Comment POST zahteva'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Struktura Comment POST odgovora'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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
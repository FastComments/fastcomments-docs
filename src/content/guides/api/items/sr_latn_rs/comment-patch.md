[api-resource-header-start name = 'Comment'; route = 'PATCH /api/v1/comments/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Ovaj API endpoint omogućava ažuriranje jednog komentara.

Napomene:

- Ovaj API može ažurirati comment widget "uživo" ako je potrebno (ovo povećava osnovni `creditsCost` sa `1` na `2`).
  - Ovo može učiniti migraciju komentara između stranica "uživo" (menjanjem `urlId`).
  - Migracije koštaju dodatnih `2` kredita jer se stranice prethodno izračunavaju, što je intenzivno za CPU.
- Za razliku od create API-ja, ovaj API NEĆE automatski kreirati korisničke objekte u našem sistemu ako je email prosleđen.
- Komentari ažurirani putem ovog API-ja i dalje mogu biti proveravani na spam ako je potrebno.
- Konfiguracija poput maksimalne dužine komentara, ako je podešena preko Customization Rule admin stranice, primenjuje se i ovde.
- Da biste omogućili korisnicima da ažuriraju tekst svog komentara, dovoljno je da navedete `comment` u telu zahteva. Mi ćemo generisati rezultujući `commentHTML`.
  - Ako definirate i `comment` i `commentHTML`, nećemo automatski generisati HTML.
  - Ako korisnik doda spominjanja (mentions) ili heštegove u novi tekst, oni će i dalje biti obrađeni kao kod `POST` API-ja.
- Prilikom ažuriranja `commenterEmail` na komentaru, najbolje je navesti i `userId`. U suprotnom, morate osigurati da korisnik sa ovim emailom pripada vašem tenantu, inače će zahtev biti odbijen.
- Ako je ciljni komentar zaključan (`isLocked: true`), zahtev se odbija sa `code: 'locked'`. Prvo otključajte komentar, ažurirajte ga, a zatim ga ponovo zaključajte ako je potrebno.


[inline-code-attrs-start title = 'Minimalni primer PATCH cURL zahteva za komentar'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/comments/some-comment-id?tenantId=demo&API_KEY=DEMO_API_SECRET&isLive=true' \
  --header 'Content-Type: application/json' \
  --data '{
	"comment": "some-new-comment-text"
}'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura PATCH zahteva za komentar'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Struktura PATCH odgovora za komentar'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface CommentPatchResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id' | 'empty-comment' | 'comment-too-big' | 'hash-tags-readonly' | 'mentions-readonly' | 'invalid-user' | 'unauthorized' | 'invalid-date' | 'invalid-name' | 'invalid-name-is-email' | 'banned' | 'invalid-email' | 'invalid-input' | 'missing-id' | 'not-found' | 'locked'
    /** Included on failure. **/
    reason?: string
}
[inline-code-end]
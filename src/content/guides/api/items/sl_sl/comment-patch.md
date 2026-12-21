[api-resource-header-start name = 'Comment'; route = 'PATCH /api/v1/comments/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Ta API končna točka omogoča posodobitev enega komentarja.

Opombe:

- Ta API lahko po želji posodobi pripomoček za komentarje "v živo" (to poveča osnovni `creditsCost` z `1` na `2`).
  - To lahko omogoči migracijo komentarjev med stranmi "v živo" (sprememba `urlId`).
  - Migracije stanejo dodatnih `2` kredita, saj so strani vnaprej izračunane in je to intenzivno za CPU.
- Za razliko od API-ja za ustvarjanje ta API NE bo samodejno ustvaril uporabniških objektov v našem sistemu, če je podan e-poštni naslov.
- Komentarji, posodobljeni prek tega API-ja, lahko po želji še vedno preverjeni za spam.
- Konfiguracija, kot je največja dolžina komentarja, če je nastavljena prek skrbniške strani Customization Rule, velja tudi tukaj.
- Če želite uporabnikom omogočiti posodobitev besedila komentarja, lahko v telesu zahteve preprosto določite `comment`. Rezultat `commentHTML` bomo generirali sami.
  - Če določite tako `comment` kot `commentHTML`, HTML ne bomo samodejno generirali.
  - Če uporabnik v novem besedilu doda omembe ali hashtag-e, bo to še vedno obdelano kot pri API-ju `POST`.
- Pri posodabljanju `commenterEmail` pri komentarju je najbolje, da določite tudi `userId`. Sicer morate zagotoviti, da uporabnik s tem e-poštnim naslovom pripada vašemu najemniku, sicer bo zahteva spodletela.
- Če je ciljni komentar zaklenjen (`isLocked: true`), je zahteva zavrnjena s `code: 'locked'`. Najprej odklenite komentar, ga posodobite, nato pa ga po želji ponovno zaklenite.


[inline-code-attrs-start title = 'Primer minimalne zahteve PATCH za komentar s cURL'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/comments/some-comment-id?tenantId=demo&API_KEY=DEMO_API_SECRET&isLive=true' \
  --header 'Content-Type: application/json' \
  --data '{
	"comment": "some-new-comment-text"
}'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura zahteve PATCH za komentar'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface CommentPatchQueryParams {
    tenantId: string
    API_KEY: string
	/** Uporabnik, ki izvaja posodobitev. Po želji lahko uporabimo za preverjanje, ali lahko ureja komentar.  **/
    contextUserId?: string
	/** Ali naj preverimo, ali nov komentar izgleda kot spam?  **/
    doSpamCheck?: 'true' | 'false'
	/** Ali naj se komentar prikaže "v živo" uporabnikom, ki si ogledujejo primerke pripomočka za komentarje z istim urlId. OPOMBA: Podvoji ceno kredita z 1 na 2. **/
    isLive?: 'true' | 'false'
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura odgovora PATCH za komentar'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface CommentPatchResponse {
    status: 'success' | 'failed'
    /** Vključeno ob napaki. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id' | 'empty-comment' | 'comment-too-big' | 'hash-tags-readonly' | 'mentions-readonly' | 'invalid-user' | 'unauthorized' | 'invalid-date' | 'invalid-name' | 'invalid-name-is-email' | 'banned' | 'invalid-email' | 'invalid-input' | 'missing-id' | 'not-found' | 'locked'
    /** Vključeno ob napaki. **/
    reason?: string
}
[inline-code-end]
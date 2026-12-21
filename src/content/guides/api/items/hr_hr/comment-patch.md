[api-resource-header-start name = 'Comment'; route = 'PATCH /api/v1/comments/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Ovaj API endpoint omogućuje ažuriranje jednog komentara.

Napomene:

- Ovaj API može ažurirati widget komentara "uživo" ako je to poželjno (to povećava osnovni `creditsCost` s `1` na `2`).
  - To može učiniti migraciju komentara između stranica "uživo" (mijenjanjem `urlId`).
  - Migracije koštaju dodatnih `2` kredita jer se stranice prethodno izračunavaju, što je intenzivno za CPU.
- Za razliku od API-ja za stvaranje, ovaj API NEĆE automatski stvarati korisničke objekte u našem sustavu ako je naveden email.
- Komentari ažurirani putem ovog API-ja i dalje se mogu provjeravati na spam ako je to poželjno.
- Konfiguracija poput maksimalne duljine komentara, ako je konfigurirana putem admin stranice Customization Rule, primjenjuje se i ovdje.
- Da biste korisnicima omogućili ažuriranje teksta komentara, možete jednostavno navesti `comment` u tijelu zahtjeva. Mi ćemo generirati rezultirajući `commentHTML`.
  - Ako definirate i `comment` i `commentHTML`, nećemo automatski generirati HTML.
  - Ako korisnik doda spominjanja ili hashtagove u novi tekst, i dalje će se obrađivati kao kod `POST` API-ja.
- Prilikom ažuriranja `commenterEmail` na komentaru, najbolje je navesti i `userId`. Inače morate osigurati da korisnik s tim emailom pripada vašem tenantu, ili će zahtjev propasti.  
- Ako je ciljni komentar zaključan (`isLocked: true`), zahtjev se odbija s `code: 'locked'`. Prvo otključajte komentar, ažurirajte ga, a zatim ga ponovno zaključajte ako je to poželjno.


[inline-code-attrs-start title = 'Minimalni primjer PATCH cURL zahtjeva za komentar'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/comments/some-comment-id?tenantId=demo&API_KEY=DEMO_API_SECRET&isLive=true' \
  --header 'Content-Type: application/json' \
  --data '{
	"comment": "some-new-comment-text"
}'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura PATCH zahtjeva za komentar'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface CommentPatchQueryParams {
    tenantId: string
    API_KEY: string
	/** Korisnik koji radi ažuriranje. Ako je poželjno, može se koristiti za provjeru može li uređivati komentar.  **/
    contextUserId?: string
	/** Trebamo li provjeriti izgleda li novi komentar kao spam?  **/
    doSpamCheck?: 'true' | 'false'
	/** Treba li se komentar prikazivati "uživo" korisnicima koji gledaju instance widgeta komentara s istim urlId. NAPOMENA: Udvostručuje cijenu kredita s 1 na 2. **/
    isLive?: 'true' | 'false'
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura PATCH odgovora za komentar'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface CommentPatchResponse {
    status: 'success' | 'failed'
    /** Uključeno u slučaju neuspjeha. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id' | 'empty-comment' | 'comment-too-big' | 'hash-tags-readonly' | 'mentions-readonly' | 'invalid-user' | 'unauthorized' | 'invalid-date' | 'invalid-name' | 'invalid-name-is-email' | 'banned' | 'invalid-email' | 'invalid-input' | 'missing-id' | 'not-found' | 'locked'
    /** Uključeno u slučaju neuspjeha. **/
    reason?: string
}
[inline-code-end]
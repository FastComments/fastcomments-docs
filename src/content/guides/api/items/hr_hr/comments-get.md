[api-resource-header-start name = 'Comment'; route = 'GET /api/v1/comments'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Ovaj API se koristi za dohvaćanje komentara za prikaz korisniku. Na primjer, automatski filtrira
neodobrene ili spam komentare.

Trošak se temelji na broju vraćenih komentara, i iznosi `1 kredit na 30` vraćenih komentara, s minimumom od `1`.
Zahtjevi bez `urlId`, `userId` ili `hashTag` pretražuju cijeli vaš tenant i koštaju `10x` više. Na primjer, dohvaćanje 150 komentara
košta `5` kredita s `urlId`, a `50` kredita samo s `fromDate`.

### Paginacija

Paginacija se može izvesti na jedan od dva načina, ovisno o zahtjevima za performansama i slučaju upotrebe:

1. Najbrže: **Prethodno izračunata paginacija**:
   1. Tako FastComments radi kada koristite naše gotove widgete i klijente.
   2. Klik na "sljedeće" jednostavno povećava broj stranice.
   3. Možete to zamisliti kao dohvaćanje iz key-value spremišta.
   4. Na taj način jednostavno definirajte parametar `page` počevši od `0` i smjer sortiranja kao `direction`.
   5. Veličine stranica mogu se prilagoditi putem pravila prilagodbe.
2. Najfleksibilnije: **Fleksibilna paginacija**:
   1. Na taj način možete definirati prilagođene parametre `limit` i `skip`. Ne prosljeđujte `page`.
   2. Podržan je i smjer sortiranja `direction`.
   3. `limit` je ukupan broj koji se vraća nakon primjene `skip`.
      - Primjer: postavite `skip = 200, limit = 100` kada je `page size = 100` i `page = 2`.
   4. Podređeni komentari i dalje se računaju u paginaciji. To možete zaobići pomoću opcije `asTree`.
      - Podređene komentare možete paginirati putem `limitChildren` i `skipChildren`.
      - Dubinu vraćenih niti možete ograničiti putem `maxTreeDepth`.

### Niti (Threads)

1. Kada koristite `Prethodno izračunatu paginaciju`, komentari su grupirani po *stranicama* i komentari u nitima utječu na ukupnu stranicu.
   1. Na taj način niti se mogu odrediti na klijentu na temelju `parentId`.
   2. Na primjer, sa stranicom koja ima jedan komentar najviše razine i 29 odgovora, te postavljanjem `page=0` u API-ju - dobit ćete samo komentar najviše razine i 29 podređenih komentara.
2. Kada koristite `Fleksibilnu paginaciju`, možete definirati parametar `parentId`.
   1. Postavite ovo na null da dobijete samo komentare najviše razine.
   2. Zatim za pregled niti ponovno pozovite API i proslijedite `parentId`.
   3. Uobičajeno rješenje je napraviti API poziv za komentare najviše razine, a zatim paralelne API pozive za dohvaćanje komentara podređenih komentara svakog komentara.
3. __NOVO od veljače 2023!__ Dohvat kao stablo koristeći `&asTree=true`.
   1. To možete zamisliti kao `Fleksibilnu paginaciju kao stablo`.
   2. U paginaciji se računaju samo komentari najviše razine.
   3. Postavite `parentId=null` da stablo počne od korijena (morate postaviti `parentId`).
   4. Postavite `skip` i `limit` za paginaciju.
   5. Postavite `asTree` na `true`.
   6. Trošak u kreditima povećava se `2x`, jer naš backend u ovom scenariju mora obaviti puno više posla.
   7. Postavite `maxTreeDepth`, `limitChildren` i `skipChildren` po želji.

### Objašnjenje stabala

Kada koristite `asTree`, paginacija može biti teška za razumijevanje. Evo korisne grafike:

<div class="screenshot white-bg">
    <div class="title">Dijagram paginacije stabla</div>
    <img class="screenshot-image" src="/images/fastcomments-comments-api-tree.png" alt="Dijagram paginacije stabla" />
</div>

### Dohvaćanje komentara u kontekstu korisnika

API `/comments` može se koristiti u dva konteksta, za različite slučajeve upotrebe:

- Za vraćanje komentara sortiranih i označenih informacijama za izgradnju vlastitog klijenta.
  - U tom slučaju definirajte query parametar `contextUserId`.
- Za dohvaćanje komentara iz vašeg backenda za prilagođene integracije.
  - Platforma će zadano koristiti ovo bez `contextUserId`.

[inline-code-attrs-start title = 'Prethodno izračunata paginacija komentara'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&page=0&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR'
[inline-code-end]

[inline-code-attrs-start title = 'Fleksibilna paginacija komentara'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10'
[inline-code-end]

[inline-code-attrs-start title = 'Fleksibilna paginacija komentara u kontekstu korisnika'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10&contextUserId=my-user-id'
[inline-code-end]

[inline-code-attrs-start title = 'Fleksibilna paginacija komentara u kontekstu korisnika, samo komentari najviše razine'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10&contextUserId=my-user-id&parentId=null'
[inline-code-end]

### Dohvaćanje komentara kao stabla

Moguće je dobiti komentare vraćene kao stablo, pri čemu paginacija računa samo komentare najviše razine.

[inline-code-attrs-start title = 'Komentari kao stablo u kontekstu korisnika'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10&contextUserId=my-user-id&parentId=null&asTree=true'
[inline-code-end]

Želite dobiti samo komentare najviše razine i neposredne podređene komentare? Evo jednog načina:

[inline-code-attrs-start title = 'Komentari kao stablo s maksimalnom dubinom'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10&contextUserId=my-user-id&parentId=null&asTree=true&maxTreeDepth=1&limitChildren=10'
[inline-code-end]

Međutim, u svom UI-ju možda trebate znati treba li prikazati gumb "prikaži odgovore" na
svakom komentaru. Prilikom dohvaćanja komentara kao stabla postoji svojstvo `hasChildren` koje se
dodaje komentarima kada je primjenjivo.

### Dohvaćanje komentara kao stabla, pretraživanje po hashtagu

Moguće je pretraživati po hashtagu koristeći API, u cijelom vašem tenantu (nije ograničeno na jednu stranicu ili `urlId`).

U ovom primjeru izostavljamo `urlId` i pretražujemo po više hashtagova. API će vratiti samo komentare koji imaju sve tražene hashtagove.

[inline-code-attrs-start title = 'Komentari kao stablo u kontekstu korisnika, po hashtagu'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10&contextUserId=my-user-id&parentId=null&asTree=true&hashTag=TestTag&hashTag=OtherTestTag'
[inline-code-end]

### Svi parametri zahtjeva

[inline-code-attrs-start title = 'Struktura zahtjeva za komentare'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface CommentsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** The urlId (page url, or article id) the comments are associated with. **/
    urlId?: string
    /** Limit the comments returned by this user. **/
    userId?: string
    /** Use this to search by hashtag. To drill down to the intersection of multiple hashtags, do &hashTag=a&hashTag=b. **/
    hashTag?: string
    /** Only return comments with a date at or after this time, in milliseconds since epoch. Without urlId, userId, or hashTag the credit cost is 10x. **/
    fromDate?: number
    /** Only return comments with a date at or before this time, in milliseconds since epoch. Without urlId, userId, or hashTag the credit cost is 10x. **/
    toDate?: number
    /** The sort direction. Default is MR (Most Relevant). Other options are OF (Oldest First) and NF (Newest First). **/
    direction?: 'MR' | 'OF' | 'NF'
    /** Precalculated Pagination: The page to fetch, starting with 0. Pass -1 for all comments (up to 250). **/
    page?: number
    /** Flexible Pagination: How many comments should we return? **/
    limit?: number
    /** Flexible Pagination: How many child comments should we return for each parent? **/
    limitChildren?: number
    /** Flexible Pagination: How many comments should we skip? **/
    skip?: number
    /** Flexible Pagination: How many child comments should we skip for each parent? **/
    skipChildren?: number
    /** For determining blocked and flagged comments. **/
    contextUserId?: string
    /** For determining blocked and flagged comments. **/
    anonUserId?: string
    /** For fetching child comments. **/
    parentId?: string
    /** For fetching as a tree. **/
    asTree?: boolean
    /** How far into the tree should we return data? 0 returns no children. 1 returns immediate children, etc. **/
    maxTreeDepth?: number
}
[inline-code-end]

### Odgovor

[inline-code-attrs-start title = 'Struktura odgovora za komentare'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface CommentsResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id' | 'missing-date' | 'unauthorized-page' | 'invalid-pagination-request' | 'invalid-limit' | 'invalid-limit-children' | 'invalid-skip' | 'invalid-skip-children' | 'invalid-max-tree-depth'
    /** Included on failure. **/
    reason?: string
    /** The comments! **/
    comments: Comment[]
}
[inline-code-end]

### Korisni savjeti

#### URL ID

Vjerojatno želite koristiti `Comment` API s parametrom `urlId`. Prvo možete pozvati `Pages` API da vidite kako izgledaju `urlId` vrijednosti dostupne vama.

#### Anonimne radnje

Za anonimno komentiranje vjerojatno želite proslijediti `anonUserId` prilikom dohvaćanja komentara, te prilikom prijave (flagging) i blokiranja.

(!) Ovo je obavezno za mnoge trgovine aplikacija jer korisnici moraju moći prijaviti sadržaj koji su stvorili korisnici, a koji mogu vidjeti, čak i ako nisu prijavljeni. Nečinjenje toga može uzrokovati uklanjanje vaše aplikacije iz te trgovine.

#### Komentari se ne vraćaju

Provjerite jesu li vaši komentari odobreni i nisu spam.
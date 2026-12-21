[api-resource-header-start name = 'Comment'; route = 'GET /api/v1/comments'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Ta API se uporablja za pridobivanje komentarjev za prikaz uporabniku. Na primer, samodejno filtrira
neodobrene ali spam komentarje.

Stroški temeljijo na številu vrnjenih komentarjev, in sicer `1 kredit na 30` vrnjenih komentarjev, z najmanj `1`.
Zahteve brez `urlId`, `userId` ali `hashTag` iščejo po celotnem najemniku (tenant) in stanejo `10x` več. Na primer, pridobivanje 150 komentarjev
stane `5` kreditov z `urlId` in `50` kreditov samo z `fromDate`.

### Paginacija

Paginacijo lahko izvedemo na dva načina, odvisno od zahtev glede zmogljivosti in primera uporabe:

1. Najhitrejše: **Vnaprej izračunana paginacija**:
   1. Tako deluje FastComments, ko uporabljate naše vgrajene pripomočke (widgets) in odjemalce.
   2. Klik na "naprej" preprosto poveča številko strani.
   3. Lahko si to predstavljate kot pridobivanje iz shrame ključ-vrednost.
   4. Na ta način preprosto definirate parameter `page`, ki se začne pri `0`, in smer sortiranja kot `direction`.
   5. Velikost strani je mogoče prilagoditi prek pravil prilagoditve.
2. Najbolj prilagodljivo: **Prilagodljiva paginacija**:
   1. Na ta način lahko definirate parametra `limit` in `skip` po meri. Ne podajajte `page`.
   2. Podprta je tudi smer sortiranja `direction`.
   3. `limit` je skupno število za vrnitev po uporabi `skip`.
      - Primer: nastavite `skip = 200, limit = 100`, ko je `page size = 100` in `page = 2`.
   4. Podrejeni komentarji se še vedno štejejo v paginaciji. Temu se lahko izognete z možnostjo `asTree`.
      - Podrejene lahko paginirate prek `limitChildren` in `skipChildren`.
      - Globino vrnjenih niti lahko omejite prek `maxTreeDepth`.

### Niti (Threads)

1. Pri uporabi `Vnaprej izračunane paginacije` so komentarji grupirani po *straneh* in komentarji v nitih vplivajo na celotno stran.
   1. Na ta način je mogoče nite določiti na odjemalcu na podlagi `parentId`.
   2. Na primer, pri strani z enim komentarjem najvišje ravni in 29 odgovori ter nastavitvijo `page=0` v API - dobili boste samo komentar najvišje ravni in teh 29 podrejenih.
2. Pri uporabi `Prilagodljive paginacije` lahko definirate parameter `parentId`.
   1. To nastavite na null, da dobite samo komentarje najvišje ravni.
   2. Za ogled nit nato znova pokličite API in podajte `parentId`.
   3. Pogosta rešitev je klic API za komentarje najvišje ravni in nato vzporedni klici API za pridobivanje komentarjev podrejenih vsakega komentarja.
3. __NOVO od februarja 2023!__ Pridobivanje kot drevo z uporabo `&asTree=true`.
   1. Lahko si to predstavljate kot `Prilagodljivo paginacijo kot drevo`.
   2. V paginaciji se štejejo samo komentarji najvišje ravni.
   3. Nastavite `parentId=null`, da drevo začnete pri korenu (nastaviti morate `parentId`).
   4. Nastavite `skip` in `limit` za paginacijo.
   5. Nastavite `asTree` na `true`.
   6. Stroški kreditov se povečajo za `2x`, saj mora naš zaledni sistem v tem scenariju opraviti veliko več dela.
   7. Po želji nastavite `maxTreeDepth`, `limitChildren` in `skipChildren`.

### Drevesa razložena

Pri uporabi `asTree` je paginacijo lahko težko razumeti. Tukaj je uporabna slika:

<div class="screenshot white-bg">
    <div class="title">Diagram paginacije drevesa</div>
    <img class="screenshot-image" src="/images/fastcomments-comments-api-tree.png" alt="Diagram paginacije drevesa" />
</div>

### Pridobivanje komentarjev v kontekstu uporabnika

API `/comments` lahko uporabite v dveh kontekstih, za različne primere uporabe:

- Za vračanje komentarjev, sortiranih in označenih z informacijami za izgradnjo lastnega odjemalca.
  - V tem primeru definirate parameter poizvedbe `contextUserId`.
- Za pridobivanje komentarjev iz vašega zalednega sistema za prilagojene integracije.
  - Platforma bo privzeto uporabila to brez `contextUserId`.

[inline-code-attrs-start title = 'Komentarji - vnaprej izračunana paginacija'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&page=0&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR'
[inline-code-end]

[inline-code-attrs-start title = 'Komentarji - prilagodljiva paginacija'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10'
[inline-code-end]

[inline-code-attrs-start title = 'Komentarji - prilagodljiva paginacija v kontekstu uporabnika'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10&contextUserId=my-user-id'
[inline-code-end]

[inline-code-attrs-start title = 'Komentarji - prilagodljiva paginacija v kontekstu uporabnika, samo komentarji najvišje ravni'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10&contextUserId=my-user-id&parentId=null'
[inline-code-end]

### Pridobivanje komentarjev kot drevo

Komentarje je mogoče dobiti kot drevo, kjer paginacija šteje samo komentarje najvišje ravni.

[inline-code-attrs-start title = 'Komentarji kot drevo v kontekstu uporabnika'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10&contextUserId=my-user-id&parentId=null&asTree=true'
[inline-code-end]

Želite dobiti samo komentarje najvišje ravni in neposredne podrejene? Tukaj je en način:

[inline-code-attrs-start title = 'Komentarji kot drevo z največjo globino'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10&contextUserId=my-user-id&parentId=null&asTree=true&maxTreeDepth=1&limitChildren=10'
[inline-code-end]

Vendar pa v vašem vmesniku morda morate vedeti, ali prikazati gumb "prikaži odgovore" na
vsakem komentarju. Pri pridobivanju komentarjev kot drevo obstaja lastnost `hasChildren`, ki se
doda komentarjem, kadar je to primerno.

### Pridobivanje komentarjev kot drevo, iskanje po hash oznaki

Z API-jem je mogoče iskati po hash oznakah (hashtag) po celotnem najemniku (ne omejeno na eno stran ali `urlId`).

V tem primeru izpustimo `urlId` in iščemo po več hash oznakah. API bo vrnil samo komentarje, ki imajo vse zahtevane hash oznake.

[inline-code-attrs-start title = 'Komentarji kot drevo v kontekstu uporabnika, po hash oznaki'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10&contextUserId=my-user-id&parentId=null&asTree=true&hashTag=TestTag&hashTag=OtherTestTag'
[inline-code-end]

### Vsi parametri zahteve

[inline-code-attrs-start title = 'Struktura zahteve Comments'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Struktura odgovora Comments'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

### Uporabni nasveti

#### URL ID

Verjetno želite uporabiti API `Comment` s parametrom `urlId`. Najprej lahko pokličete API `Pages`, da vidite, kako izgledajo vrednosti `urlId`, ki so vam na voljo.

#### Anonimna dejanja

Za anonimno komentiranje verjetno želite podati `anonUserId` pri pridobivanju komentarjev ter pri označevanju (flagging) in blokiranju.

(!) To je obvezno za številne trgovine aplikacij, saj morajo uporabniki lahko označiti vsebino, ki so jo ustvarili uporabniki in jo vidijo, tudi če niso prijavljeni. Če tega ne storite, lahko vaša aplikacija odstranjena iz te trgovine.

#### Komentarji se ne vračajo

Preverite, ali so vaši komentarji odobreni in da niso spam.
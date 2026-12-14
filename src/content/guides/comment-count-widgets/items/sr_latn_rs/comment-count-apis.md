Postoji nekoliko endpointa za dobijanje brojača, u zavisnosti od toga šta želite i da li želite da ih dobijete iz pretraživača, sa servera ili korišćenjem
API SDK-a.

## Javni brojači komentara

Javne brojače komentara možete dobiti korišćenjem gornjih vidžeta ili API-ja koje oni koriste. Ovi API-ji su nepromenjeni od 2019. godine i
nikada neće biti menjani.

[inline-code-attrs-start title = 'Endpoint za pojedinačni brojač'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://fastcomments.com/widgets/comment-count/:tenantId?urlId=page_id_or_url
[inline-code-end]

Ovo vraća strukturu poput:

[inline-code-attrs-start title = 'Odgovor endpointa za pojedinačni brojač'; type = 'json'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{"count":0,"postfix":"comments"}
[inline-code-end]

Svojstvo `postfix` je uvek uključeno.

[inline-code-attrs-start title = 'Endpoint za grupni brojač'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://fastcomments.com/widgets/comment-count-bulk/:tenantId?urlIds=x,y,z
[inline-code-end]

Ovo vraća strukturu poput:

[inline-code-attrs-start title = 'Odgovor endpointa za grupni brojač'; type = 'json'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{
    "status": "success",
    "translations": {
        "t174": "0 Comments",
        "t175": "1 Comment",
        "t176": "[count] Comments"
    },
    "counts": {
        "x": 10
    }
}
[inline-code-end]

Objekat `counts` je popunjen samo za stranice koje imaju brojače, pa tretirajte `urlId` koji nedostaje u `counts` kao nula komentara. Svaki ključ u `counts` je `urlId` tačno onako kako ste ga poslali. Mapa `translations` je uvek prisutna jer se koristi za vidžet.

Možete zatražiti do 2.000 `urlIds` po pozivu. Zahtevi sa više vraćaju `422` sa kodom `too-many-ids`. Da biste dobili brojače za više stranica, podelite ih na nekoliko poziva.

Grupni endpoint je najbolji način za prikaz brojača za listu stranica, poput indeksa članaka ili stranice kategorije. Jedan poziv pokriva celu listu, iz pretraživača ili sa vašeg servera. Nije potreban API ključ.

### Krediti

Svaki poziv javnim endpointima za brojače koristi jedan Small Widget Credit, a ne API kredite. Grupni poziv koristi jedan kredit bez obzira na broj `urlIds` koje sadrži, tako da dobijanje brojača za listu od 50 članaka u jednom grupnom pozivu košta 1 kredit umesto 50.

### Ponašanje javnih endpointa / Keširanje

Javni endpointi imaju mehanizam keširanja od 60 sekundi za obradu skokova u saobraćaju. Interno je to LRU keš u memoriji po niti na serveru,
tako da možete videti da se brojači blago menjaju (privremeno porastu pa se vrate) kada ljudi ostavljaju mnogo komentara.

Javni endpointi uvek vraćaju *ukupan* broj komentara, a ne broj korenskih komentara.

### Server-side API-ji / SDK

Način da dobijete komentare sa svog servera je da pozovete [Pages API](/guide-api.html#page-structure) i dobijete objekat stranice, koji sadrži ukupan broj komentara
i broj korenskih komentara. Pružamo SDK-ove koji vam omogućavaju da pozovete ovaj API bez ručnog konstruisanja API zahteva, i pružaju tipizirane povratne vrednosti.

`GET /api/v1/pages/by-url-id` vraća jednu stranicu. `GET /api/v1/pages` vraća sve stranice na vašem nalogu u jednom odgovoru, bez paginacije, pa je na sajtu sa
mnogo stranica namenjen za povremenu potpunu sinhronizaciju, a ne za prikazivanje brojača. Da biste prikazali brojače za više stranica odjednom, koristite gore pomenuti grupni endpoint za brojače.
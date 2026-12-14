Postoji nekoliko endpointa za dohvaćanje brojača, ovisno o tome što želite i želite li ih dohvatiti iz preglednika, poslužitelja ili pomoću
API SDK-a.

## Javni brojači komentara

Javne brojače komentara možete dohvatiti pomoću gornjih widgeta ili API-ja koje oni koriste. Ovi API-ji su nepromijenjeni od 2019. i
nikada se neće promijeniti.

[inline-code-attrs-start title = 'Endpoint za jedan brojač'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://fastcomments.com/widgets/comment-count/:tenantId?urlId=page_id_or_url
[inline-code-end]

Ovo će vratiti strukturu poput:

[inline-code-attrs-start title = 'Odgovor endpointa za jedan brojač'; type = 'json'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{"count":0,"postfix":"comments"}
[inline-code-end]

Svojstvo `postfix` je uvijek uključeno.

[inline-code-attrs-start title = 'Endpoint za masovne brojače'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://fastcomments.com/widgets/comment-count-bulk/:tenantId?urlIds=x,y,z
[inline-code-end]

Ovo će vratiti strukturu poput:

[inline-code-attrs-start title = 'Odgovor endpointa za masovne brojače'; type = 'json'; isFunctional = false; inline-code-attrs-end]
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

Objekt `counts` je popunjen samo za stranice koje imaju brojače, pa tretirajte `urlId` koji nedostaje u `counts` kao nula komentara. Svaki ključ u `counts` je `urlId` točno onako kako ste ga poslali. Mapa `translations` je uvijek prisutna jer se koristi za widget.

Možete zatražiti do 2.000 `urlIds` po pozivu. Zahtjevi s više vraćaju `422` s kodom `too-many-ids`. Za dohvaćanje brojača za više stranica, podijelite ih u nekoliko poziva.

Masovni endpoint je najbolji način za prikaz brojača za popis stranica, poput indeksa članaka ili stranice kategorije. Jedan poziv pokriva cijeli popis, iz preglednika ili s vašeg poslužitelja. Nije potreban API ključ.

### Krediti

Svaki poziv javnim endpointima za brojače koristi jedan Small Widget Credit, a ne API kredite. Masovni poziv koristi jedan kredit bez obzira na broj `urlIds` koje sadrži, pa dohvaćanje brojača za popis od 50 članaka u jednom masovnom pozivu košta 1 kredit umjesto 50.

### Ponašanje javnih endpointa / Predmemorija

Javni endpointi imaju mehanizam predmemorije od 60 sekundi za rukovanje skokovima u prometu. Interno je to LRU predmemorija u memoriji po niti na poslužitelju,
pa možete vidjeti da se brojači blago mijenjaju (privremeno porastu pa se vrate) kada ljudi ostavljaju mnogo komentara.

Javni endpointi uvijek vraćaju *ukupni* broj komentara, a ne broj korijenskih komentara.

### API-ji na strani poslužitelja / SDK

Način za dohvaćanje komentara s vašeg poslužitelja je pozivanje [Pages API-ja](/guide-api.html#page-structure) i dohvaćanje objekta stranice, koji sadrži ukupni broj komentara
i broj korijenskih komentara. Pružamo SDK-ove koji vam omogućuju pozivanje ovog API-ja bez ručne izrade API zahtjeva, te pružaju tipizirane povratne vrijednosti.

`GET /api/v1/pages/by-url-id` vraća jednu stranicu. `GET /api/v1/pages` vraća sve stranice na vašem računu u jednom odgovoru, bez paginacije, pa je na stranici s
mnogo stranica namijenjen za povremenu potpunu sinkronizaciju, a ne za prikazivanje brojača. Za prikaz brojača za više stranica odjednom, koristite gore navedeni masovni endpoint za brojače.
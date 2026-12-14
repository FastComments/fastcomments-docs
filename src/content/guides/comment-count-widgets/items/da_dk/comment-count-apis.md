Der er et par endpoints til at hente tællingerne, afhængigt af hvad du har brug for, og om du vil hente dem fra en browser, en server eller via
API SDK'en.

## Offentlige kommentartællinger

Du kan hente de offentlige kommentartællinger via widgets ovenfor eller via de API'er, de bruger. Disse API'er er uændrede siden 2019 og
vil aldrig ændre sig.

[inline-code-attrs-start title = 'Endpoint for enkelttælling'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://fastcomments.com/widgets/comment-count/:tenantId?urlId=page_id_or_url
[inline-code-end]

Dette returnerer en struktur som:

[inline-code-attrs-start title = 'Svar fra endpoint for enkelttælling'; type = 'json'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{"count":0,"postfix":"comments"}
[inline-code-end]

Egenskaben `postfix` er altid inkluderet.

[inline-code-attrs-start title = 'Endpoint for bulk-tælling'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://fastcomments.com/widgets/comment-count-bulk/:tenantId?urlIds=x,y,z
[inline-code-end]

Dette returnerer en struktur som:

[inline-code-attrs-start title = 'Svar fra endpoint for bulk-tælling'; type = 'json'; isFunctional = false; inline-code-attrs-end]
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

Objektet `counts` er kun udfyldt for sider, der har tællinger, så behandl en `urlId`, der mangler i `counts`, som nul kommentarer. Hver nøgle i `counts` er `urlId` præcis, som du sendte den. Map'en `translations` er altid til stede, da den bruges til widget'en.

Du kan anmode om op til 2.000 `urlIds` pr. kald. Anmodninger med flere returnerer en `422` med koden `too-many-ids`. For at hente tællinger for flere sider, opdel dem over flere kald.

Bulk-endpointet er den bedste måde at vise tællinger for en liste af sider på, f.eks. et artikelindeks eller en kategoriside. Ét kald dækker hele listen, fra browseren eller fra din server. Der er ikke brug for nogen API-nøgle.

### Kreditter

Hvert kald til de offentlige tælle-endpoints bruger én Small Widget Credit og ingen API-kreditter. Et bulk-kald bruger én kredit uanset hvor mange `urlIds` det indeholder, så at hente tællingerne for en liste med 50 artikler i ét bulk-kald koster 1 kredit i stedet for 50.

### Offentlig endpoint-adfærd / caching

De offentlige endpoints har en 60-sekunders cachemekanisme til at håndtere trafikspidser. Internt er dette en per-tråd LRU-cache i hukommelsen på serveren,
så du kan se tællingerne ændre sig en smule (stige og derefter midlertidigt falde igen), når folk efterlader mange kommentarer.

De offentlige endpoints returnerer altid det *samlede* antal kommentarer, ikke antallet af rodkommentarer.

### Server-side API'er / SDK

Måden at hente kommentarer fra din server på er at kalde [Pages API](/guide-api.html#page-structure) og hente sideobjektet, som indeholder det samlede antal kommentarer
og antallet af rodkommentarer. Vi leverer SDK'er, der giver dig mulighed for at kalde denne API uden manuelt at konstruere API-anmodningen, og som leverer typede returværdier.

`GET /api/v1/pages/by-url-id` returnerer en enkelt side. `GET /api/v1/pages` returnerer alle sider på din konto i ét svar uden paginering, så på et websted med
mange sider er den beregnet til en lejlighedsvis fuld synkronisering, ikke til at rendere tællinger. For at vise tællinger for mange sider på én gang, brug bulk-tælle-endpointet ovenfor.
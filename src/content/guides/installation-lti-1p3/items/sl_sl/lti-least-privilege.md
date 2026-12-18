Integracija FastComments LTI 1.3 sledi načelu najmanjših privilegijev: uporablja le zahteve (claims) ob zagonu, ki so potrebne za identifikacijo uporabnika, povezavo komentarjev s pravilnim tečajem in virom ter za uporabo dovoljenj na podlagi vlog.

Preostanek te strani prikazuje vsako zahtevo, ki jo integracija uporablja, vsako storitev LTI Advantage, ki je ne zahteva, in vsako kategorijo podatkov, ki jih ne zbiramo. Ocenovalci varnosti in naročil lahko odgovore vzamejo neposredno iz spodnjih tabel.

## Podatkovni elementi, prejeti iz LMS

Vsak zagon LTI 1.3 prinaša podpisan JWT iz LMS. FastComments iz tega JWT izvleče naslednje zahteve in ne uporabi ničesar drugega:

| Polje | LTI zahteva | Namen | Obvezno | Shranjeno |
|-------|-----------|---------|----------|--------|
| Identifikator uporabnika | `sub` | Dosledno identificira uporabnika med zagoni, tako da ista oseba razrešuje na istega uporabnika FastComments SSO | Da | Da, kot del stabilnega notranjega SSO ID-ja |
| Prikazano ime | `name` | Pripis, prikazan poleg komentarjev uporabnika | Da (v primeru odsotnosti se uporabi "LMS User") | Da |
| E-pošta | `email` | Ujemanje računov, obvestila, moderiranje, korespondenca s podporo | Neobvezno (integracija deluje tudi brez nje) | Da, če je na voljo |
| URL avatarja | `picture` | Prikazan na komentarjih uporabnika | Neobvezno | Samo URL; FastComments ne prenese ali gosti slike |
| Vloge | `https://purl.imsglobal.org/spec/lti/claim/roles` | Določa, ali je uporabnik administrator, instruktor (moderator) ali učenec | Da | Izpeljane zastavice `isAdmin` / `isModerator` na seji SSO |
| Kontekst tečaja | `https://purl.imsglobal.org/spec/lti/claim/context` (`id`, `title`) | Povezuje nit komentarjev s pravilnim tečajem v LMS | Da | Da, kot del razrešenega identifikatorja strani |
| Povezava do vira | `https://purl.imsglobal.org/spec/lti/claim/resource_link` (`id`) | Povezuje komentarje s pravilno aktivnostjo ali umestitvijo orodja znotraj tečaja | Da, če je prisotno | Da, kot del razrešenega identifikatorja strani |
| ID namestitve | `https://purl.imsglobal.org/spec/lti/claim/deployment_id` | Usmerja zagon na pravilno konfiguracijo najemnika FastComments | Da | Da, v zapisu konfiguracije FastComments LTI |

## Zahteve in obsegi, deklarirani pri registraciji

Med dinamično registracijo LTI 1.3 se FastComments registrira z `scope: ""` (brez dodatnih obsegov OAuth) in deklarira le te zahteve OpenID Connect:

`iss`, `sub`, `name`, `email`, `picture`

Registrira dve vrsti sporočil:

- `LtiResourceLinkRequest` - standardni zagon tečaja v FastComments.
- `LtiDeepLinkingRequest` - omogoča instruktorjem, da orodje FastComments umestijo znotraj tečaja.

Od LMS niso zahtevani nobeni dodatni žetoni za dostop.

## Storitve LTI Advantage, ki niso zahtevane

| Storitev / obseg | Zahtevano? | Razlog |
|------------------|------------|--------|
| Names and Role Provisioning Services (NRPS) | Ne | Integracija ne potrebuje seznama udeležencev tečaja; identiteta uporabnika prispe s vsakim zagonom |
| Assignment and Grade Services (AGS) - obsegi lineitem, score, result | Ne | Integracija ne pozna ocenjevalnika |
| Deep Linking onkraj standardnega vračila umestitve | Brez dodatnih podatkov | Deep linking se uporablja le za umestitev orodja s strani instruktorja; vsebina tečaja ni naštetava. Za stile Collab Chat FastComments shrani naslov in besedilo, ki jih instruktor prilepi v svoj izbirnik, ne pa ničesar, kar bi bilo prebrano iz LMS |

## Podatki, ki jih ne zbiramo

Poleg samega LTI FastComments ne zahteva ali prejme naslednjega od LMS ali uporabnika:

| Kategorija | Zbrano? |
|----------|------------|
| Ocene študentov | Ne |
| Oddaje nalog | Ne |
| Zapisi o udeležbi | Ne |
| Popolni seznami udeležencev tečajev | Ne |
| Državni identifikatorji | Ne |
| Datum rojstva | Ne |
| Poštni naslov ali telefonska številka | Ne |
| Finančni podatki | Ne |
| Poverilnice administratorja LMS | Ne |

## Meje dostopa

- FastComments prejema podatke samo znotraj pooblaščenega zagona LTI 1.3, podpisanega z registriranimi ključi LMS. Integracija ne kliče nazaj v LMS za dodatne informacije.
- Žetoni zagona so enkratni in kratkoživi. Ponovljeni ali potekli žetoni so zavrnjeni.
- Administratorji LMS nadzorujejo, kje je orodje nameščeno znotraj svoje platforme. D2L Brightspace na primer podpira obsegovanje po org enotah na namestitev in varnostne nastavitve na namestitev, kar administratorjem omogoča, da orodje omejijo na določene tečaje ali org enote namesto da bi bilo globalno na voljo. Moodle, Blackboard, Sakai in Schoology ponujajo enakovredne kontrole na namestitev v svojih implementacijah LTI 1.3.

## Shranjevanje in hramba

FastComments hrani podatke, izpeljane iz LTI, za trajanje aktivne storitve komentiranja in v skladu s strankovimi nastavitvami hrambe. Podatki o komentarjih so shranjeni v produkcijskem shranjevanju, šifriranem v mirovanju. Ob prekinitvi računa ali pisni zahtevi za izbris FastComments izbriše ali anonimizira podatke stranke v skladu z veljavnim dogovorom.

Za podrobnosti o shranjevanju in ravnanju s podatki glejte <a href="https://fastcomments.com/privacy-policy" target="_blank">Politiko zasebnosti FastComments</a>.

## Pregledni cikel

Vsaka nova funkcija LTI, ki bi zahtevala dodatne zahteve, obsege ali storitve LTI Advantage, se pred izdajo pregleda, da se potrdi, da je zahtevani dostop nujen in sorazmeren z izdajano funkcijo.

## Kratek izpis za varnostne vprašalnike

> FastComments uporablja načelo najmanjših privilegijev in minimizacijo podatkov v svoji integraciji LTI 1.3. Integracija uporablja le zahteve zagona LTI, potrebne za avtentikacijo uporabnika (`sub`, `name`, `email`, `picture`), določitev njegove vloge in identifikacijo tečaja ter vira, ki jim komentarji pripadajo. FastComments ne zahteva Names and Role Provisioning Services, Assignment and Grade Services, podatkov ocenjevalnika, udeležbe, popolnih seznamov udeležencev ali skrbniškega dostopa do LMS. Administratorji LMS ohranjajo nadzor nad tem, v katerih org enotah, tečajih in namestitvah je orodje na voljo.
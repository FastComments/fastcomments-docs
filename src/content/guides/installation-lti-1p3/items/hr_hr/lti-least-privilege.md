Integracija FastComments LTI 1.3 slijedi načelo najmanjih privilegija: koristi samo tvrdnje (claims) potrebne za pokretanje kako bi identificirala korisnika, povezala komentare s ispravnim tečajem i resursom te primijenila dozvole temeljene na ulogama.

Ostatak ove stranice mapira svaku tvrdnju koju integracija koristi, svaku LTI Advantage uslugu koju ne zahtijeva i svaku kategoriju podataka koje ne prikuplja. Recenzenti sigurnosti i nabave mogu preuzeti odgovore izravno iz tablica u nastavku.

## Podatkovni elementi primljeni iz LMS-a

Svako LTI 1.3 pokretanje nosi potpisani JWT iz LMS-a. FastComments iz tog JWT-a izdvaja sljedeće tvrdnje i ne koristi ništa drugo:

| Polje | LTI tvrdnja | Svrha | Obavezno | Pohranjeno |
|-------|-----------|---------|----------|--------|
| Identifikator korisnika | `sub` | Dosljedno identificira korisnika kroz pokretanja tako da ista osoba odgovara istom FastComments SSO korisniku | Da | Da, kao dio stabilnog internog SSO ID-a |
| Ime za prikaz | `name` | Pripisivanje prikazano uz komentare korisnika | Da (vraća se na "LMS User" ako nedostaje) | Da |
| E-pošta | `email` | Usklađivanje računa, obavijesti, moderacija, korespondencija podrške | Neobavezno (integracija radi i bez njega) | Da kada je dostavljeno |
| URL avatara | `picture` | Prikazuje se na komentarima korisnika | Neobavezno | Samo URL; FastComments ne preuzima niti ponovno hostira sliku |
| Uloge | `https://purl.imsglobal.org/spec/lti/claim/roles` | Određuje je li korisnik administrator, instruktor (moderator) ili polaznik | Da | Izvedene `isAdmin` / `isModerator` oznake na SSO sesiji |
| Kontekst tečaja | `https://purl.imsglobal.org/spec/lti/claim/context` (`id`, `title`) | Povezuje nit komentara s ispravnim LMS tečajem | Da | Da, kao dio razriješenog identifikatora stranice |
| Poveznica resursa | `https://purl.imsglobal.org/spec/lti/claim/resource_link` (`id`) | Povezuje komentare s ispravnom aktivnošću ili smještajem alata unutar tečaja | Da kada je prisutno | Da, kao dio razriješenog identifikatora stranice |
| ID implementacije | `https://purl.imsglobal.org/spec/lti/claim/deployment_id` | Usmjerava pokretanje na ispravnu konfiguraciju FastComments klijenta | Da | Da, na FastComments LTI konfiguracijskom zapisu |

## Tvrdnje i opsezi deklarirani pri registraciji

Tijekom LTI 1.3 dinamičke registracije, FastComments registrira se s `scope: ""` (bez dodatnih OAuth opsega) i deklarira samo ove OpenID Connect tvrdnje:

`iss`, `sub`, `name`, `email`, `picture`

Registrira dvije vrste poruka:

- `LtiResourceLinkRequest` - standardno pokretanje tečaja u FastComments.
- `LtiDeepLinkingRequest` - omogućuje instruktorima da smjeste FastComments alat unutar tečaja.

Nisu zatraženi dodatni pristupni tokeni iz LMS-a.

## LTI Advantage usluge koje se ne zahtijevaju

| Usluga / opseg | Zatraženo? | Razlog |
|------------------|------------|--------|
| Names and Role Provisioning Services (NRPS) | Ne | Integracija ne treba popis tečaja; identitet korisnika stiže sa svakim pokretanjem |
| Assignment and Grade Services (AGS) - lineitem, score, result opsezi | Ne | Integracija nije svjesna evidencije ocjena |
| Deep Linking izvan standardnog povratka smještaja | Bez dodatnih podataka | Deep linking se koristi samo za smještaj alata od strane instruktora; sadržaj tečaja se ne enumerira. Za Collab Chat stilove, FastComments pohranjuje naslov i tekst koje instruktor zalijepi u vlastiti odabirnik, a ne bilo što pročitano iz LMS-a |

## Podaci koji se ne prikupljaju

Izvan samog LTI-ja, FastComments ne zahtijeva niti prima sljedeće iz LMS-a ili korisnika:

| Kategorija | Prikupljeno? |
|----------|------------|
| Ocjene studenata | Ne |
| Predaje zadataka | Ne |
| Zapisi o prisutnosti | Ne |
| Potpuni popisi tečaja | Ne |
| Državni identifikatori | Ne |
| Datum rođenja | Ne |
| Poštanska adresa ili telefonski broj | Ne |
| Financijske informacije | Ne |
| Vjerodajnice LMS administratora | Ne |

## Granice pristupa

- FastComments prima podatke samo unutar ovlaštenog LTI 1.3 pokretanja potpisanog registriranim ključevima LMS-a. Integracija ne poziva natrag LMS za dodatne informacije.
- Tokeni pokretanja su jednokratni i kratkotrajni. Ponovljeni ili istekli tokeni se odbacuju.
- LMS administratori kontroliraju gdje se alat implementira unutar svoje platforme. D2L Brightspace, na primjer, podržava opsege po implementaciji na razini org-jedinice i sigurnosne postavke po implementaciji, što administratorima omogućuje ograničavanje alata na određene tečajeve ili org-jedinice umjesto da bude globalno dostupan. Moodle, Blackboard, Sakai i Schoology nude ekvivalentne kontrole po implementaciji u svojim LTI 1.3 implementacijama.

## Pohrana i zadržavanje

FastComments zadržava podatke izvedene iz LTI-ja tijekom trajanja aktivne usluge komentiranja i prema postavkama zadržavanja koje konfigurira kupac. Podaci o komentarima pohranjuju se u produkcijskoj pohrani šifriranoj u mirovanju. U slučaju prestanka računa ili pisanog zahtjeva za brisanje, FastComments briše ili anonimizira podatke kupaca prema primjenjivom ugovoru.

Za potpune detalje o pohrani i rukovanju podacima pogledajte <a href="https://fastcomments.com/privacy-policy" target="_blank">FastComments Pravila o privatnosti</a>.

## Učestalost pregleda

Svaka nova LTI značajka koja bi zahtijevala dodatne tvrdnje, opsege ili LTI Advantage usluge pregledava se prije objave kako bi se potvrdilo da je traženi pristup potreban i proporcionalan značajci koja se objavljuje.

## Kratka izjava za sigurnosne upitnike

> FastComments primjenjuje najmanje privilegije i minimizaciju podataka u svojoj LTI 1.3 integraciji. Integracija koristi samo LTI tvrdnje za pokretanje potrebne za provjeru autentičnosti korisnika (`sub`, `name`, `email`, `picture`), određivanje njihove uloge i identifikaciju tečaja i resursa kojima komentari pripadaju. FastComments ne zahtijeva Names and Role Provisioning Services, Assignment and Grade Services, podatke o evidenciji ocjena, prisutnost, potpune popise niti administrativni pristup LMS-u. LMS administratori zadržavaju kontrolu nad org-jedinicama, tečajevima i implementacijama u kojima je alat dostupan.
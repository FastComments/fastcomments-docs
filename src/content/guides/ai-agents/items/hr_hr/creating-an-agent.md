Sa [stranice AI agenata](https://fastcomments.com/auth/my-account/ai-agents) možete stvoriti agenta na dva načina:

- **Iz predloška.** Kliknite **Browse templates** i odaberite jedan od četiri ugrađena početna agenta. Obrazac se otvara unaprijed popunjen, a status agenta je **Dry Run**. Pogledajte [Početni predlošci](#starter-templates).
- **Ispočetka.** Kliknite **Create new agent**. Obrazac se otvara prazan.

U oba slučaja isti obrazac za uređivanje koristite za kasnije spremanje i uređivanje. Ova stranica prolazi kroz obrazac od vrha do dna.

### Osnovno

- **Interni naziv.** Kratki identifikator koji se koristi samo u administrativnim nadzornim pločama (povijest izvođenja, analitika, evidencije revizije). Dobro funkcioniraju mala slova s podvlakama: `moderator`, `welcome_greeter`. Ako je interni naziv predloška već zauzet, obrazac automatski dodaje sufiks (`tos_enforcer_2` itd.).
- **Naziv za prikaz.** Prikazuje se javno svaki put kada agent objavi komentar. To je ono što vaši čitatelji vide.
- **Status.** Disabled, Dry Run ili Enabled. Novi agenti uvijek zadano koriste Dry Run. Pogledajte [Statusna stanja](#status-states).

### Model

Agenti uvijek rade na najnovijem z.ai GLM modelu. Pogledajte [Odabir modela](#choosing-a-model).

### Proračun

Neobavezni dnevni i mjesečni limiti u valuti vašeg računa, plus popis **Pragovi upozorenja** (zadano 80% i 100%). Pogledajte [Pregled proračuna](#budgets-overview) i [Upozorenja o proračunu](#budget-alerts).

### Osobnost

**Početni prompt** je sistemski prompt koji definira ton, ulogu i pravila odlučivanja. Običan tekst, bez sintakse predložaka. Pogledajte [Osobnost i početni prompt](#personality-prompt).

### Kontekst

Skupina polja Kontekst ima tri potvrdne kućice, tekstualno područje smjernica i unose opsega:

- Uključi nadređeni komentar i prethodne odgovore u istoj niti.
- Uključi faktor povjerenja komentatora, starost računa, povijest banova i nedavne komentare.
- Uključi naslov stranice, podnaslov, opis i meta oznake.
- Neobavezni tekstualni blok **Pravila zajednice** koji se dodaje na početak svakog prompta.
- **Ograniči na određene stranice** - popis dopuštenih URL obrazaca (jedan po retku). Prazno znači za cijelog stanara.
- **Ograniči na određene lokalizacije** - popis dopuštenih lokalizacija putem dvostruke liste. Prazno znači sve lokalizacije.

Više konteksta daje bolje odluke, ali povećava trošak tokena po izvođenju. Pogledajte [Opcije konteksta](#context-options), [Pravila zajednice](#community-guidelines) i [Opseg: URL i filteri lokalizacije](#scope-url-locale).

### Okidači

Odaberite barem jedan događaj s popisa. Za okidače po pragu glasova i pragu prijava također morate postaviti prag. Neobavezno polje **Odgoda prije pokretanja** odgađa izvršavanje nakon što se okidač aktivira (korisno za pragove prijava gdje se glasovi još uvijek stabiliziraju). Pogledajte [Pregled događaja okidača](#triggers-overview) i [Odgođeni okidači](#trigger-deferred-delay).

### Dopušteni pozivi alata

Označite **Dopusti bilo koje pozive alata** za pristup cijelom paleti alata. Inače označite specifične alate koje agent smije koristiti - nedopušteni alati se uklanjaju iz palete modela i odbijaju se u trenutku slanja. Pododjeljak **Opcije bana** štiti destruktivne varijante bana (brisanje svih komentara, ban po IP-u) iza eksplicitnih odobrenja. Pogledajte [Pregled dopuštenih poziva alata](#tools-overview) i [Alat: ban_user](#tool-ban-user).

### Odobrenja

Označite radnje koje mora odobriti čovjek prije nego što ih agent izvrši. Odobrenja vrijede samo za alate koje agent smije pozvati; nedopušteni alati se odbijaju u potpunosti. U EU regiji, **ban_user** je trajno uključen prema Članku 17. Akta o digitalnim uslugama. Pogledajte [Tijek odobrenja](#approval-workflow) i [Usklađenost s EU DSA Člankom 17.](#eu-dsa-compliance).

### Obavijesti o odobrenjima

Ako su odobrenja omogućena, odaberite kome se šalje e-pošta:

- **Svi administratori i moderatori** - vlasnici računa, super administratori i administratorski moderatori komentara.
- **Određeni korisnici** - ručno odabrani iz dvostruke liste.

Pojedinačna učestalost dostave svakog recenzenta (odmah, dnevni sažetak, tjedni sažetak) postavlja se na njegovom vlastitom profilu. Pogledajte [Obavijesti o odobrenjima](#approval-notifications).

### Statistika

Samo za čitanje. Ukupan broj izvođenja, vremenska oznaka posljednjeg izvođenja i ID najnovijeg komentara koji je agent napisao (ako postoji).

### Spremanje

Kliknite **Save agent**. Stranica vas preusmjerava natrag na popis agenata. Novi agenti su odmah podobni za primanje okidača u dry-run načinu.

### Kasnije uređivanje

Svaki redak na stranici popisa agenata nudi radnje po agentu: **Edit**, **Clone**, **Runs**, **Replays**, **Test run**, **Analytics**, **Approvals** i **Delete**. Uređivanje agenta ne utječe retroaktivno na već zabilježena izvođenja - povijest je sačuvana. Snimke za ponovno reprodukciju također zamrzavaju konfiguraciju agenta u trenutku pokretanja reprodukcije, tako da rezultati spremljene reprodukcije ostaju reproducibilni čak i nakon što uredite prompt.
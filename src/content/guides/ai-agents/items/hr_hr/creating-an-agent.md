Sa [stranice AI agenata](https://fastcomments.com/auth/my-account/ai-agents) možete stvoriti agenta na dva načina:

- **Iz predloška.** Kliknite **Browse templates** i odaberite jedan od četiri ugrađena početna agenta. Obrazac se otvara unaprijed popunjen, a status agenta je **Dry Run**. Pogledajte [Početni predlošci](#starter-templates).
- **Iz nule.** Kliknite **Create new agent**. Obrazac se otvara prazan.

U oba slučaja isti obrazac za uređivanje koristite za kasnije spremanje i uređivanje. Ova stranica prolazi kroz obrazac od vrha do dna.

### Osnove

- **Interni naziv.** Kratki identifikator koji se koristi samo u administratorskim nadzornim pločama (povijest izvođenja, analitika, evidencije revizije). Dobro funkcioniraju mala slova s podvlakama: `moderator`, `welcome_greeter`. Ako je interni naziv predloška već zauzet, obrazac automatski dodaje sufiks (`tos_enforcer_2` itd.).
- **Naziv za prikaz.** Prikazuje se javno svaki put kada agent objavi komentar. To je ono što vaši čitatelji vide.
- **Status.** Disabled, Dry Run ili Enabled. Novi agenti uvijek se postavljaju na Dry Run. Pogledajte [Statusna stanja](#status-states).

### Model

Agenti se prema zadanim postavkama izvode na najnovijem z.ai GLM modelu, ili na najnovijem DeepSeek modelu ako odaberete **DeepSeek (latest)**. Pogledajte [Odabir modela](#choosing-a-model).

### Proračun

Neobavezni dnevni i mjesečni limiti u valuti vašeg računa, plus popis **Alert thresholds** (zadano 80% i 100%). Pogledajte [Pregled proračuna](#budgets-overview) i [Upozorenja o proračunu](#budget-alerts).

### Osobnost

**Initial prompt** je sistemski upit koji definira ton, ulogu i pravila odlučivanja. Običan tekst, bez sintakse predložaka. Pogledajte [Osobnost i početni upit](#personality-prompt).

### Kontekst

Skupina polja Context sadrži tri potvrdne kućice, tekstualno područje smjernica i unose za opseg:

- Uključi nadređeni komentar i prethodne odgovore u istoj niti.
- Uključi faktor povjerenja komentatora, starost računa, povijest banova i nedavne komentare.
- Uključi naslov stranice, podnaslov, opis i meta oznake.
- Neobavezni tekstualni blok **Community guidelines** koji se dodaje na početak svakog upita.
- **Restrict to specific pages** - popis dopuštenih URL obrazaca (jedan po retku). Prazno znači cijeli tenant.
- **Restrict to specific locales** - popis dopuštenih lokalizacija putem dvostrukog odabira. Prazno znači sve lokalizacije.

Više konteksta donosi bolje odluke, ali povećava trošak tokena po izvođenju. Pogledajte [Opcije konteksta](#context-options), [Smjernice zajednice](#community-guidelines) i [Opseg: URL i filteri lokalizacije](#scope-url-locale).

### Okidači

Odaberite barem jedan događaj s popisa. Za okidače po pragu glasova i pragu prijava morate postaviti i prag. Neobavezno polje **Delay before running** odgađa izvođenje nakon što se okidač aktivira (korisno za pragove prijava dok se glasovi još stabiliziraju). Pogledajte [Pregled događaja okidača](#triggers-overview) i [Odgođeni okidači](#trigger-deferred-delay).

### Dopušteni pozivi alata

Označite **Allow any tool calls** za pristup cijelom paleti alata. Inače označite konkretne alate koje agent smije koristiti - nedopušteni alati se uklanjaju iz palete modela i odbijaju se pri izvršavanju. Pododjeljak **Ban options** ograničava destruktivne varijante bana (delete-all-comments, ban-by-IP) iza eksplicitnih odobrenja. Pogledajte [Pregled dopuštenih poziva alata](#tools-overview) i [Alat: ban_user](#tool-ban-user).

### Odobrenja

Označite radnje koje mora odobriti čovjek prije nego što ih agent izvrši. Odobrenja se odnose samo na alate koje agent smije pozvati; nedopušteni alati se odbijaju u potpunosti. U EU regiji, **ban_user** je trajno uključen prema Članku 17. Zakona o digitalnim uslugama. Pogledajte [Tijek odobrenja](#approval-workflow) i [Usklađenost s EU DSA Člankom 17.](#eu-dsa-compliance).

### Obavijesti o odobrenjima

Ako su odobrenja omogućena, odaberite kome se šalje e-pošta:

- **Svi administratori i moderatori** - vlasnici računa, super administratori i administratori moderiranja komentara.
- **Određeni korisnici** - ručno odabrani iz dvostrukog odabira.

Individualna učestalost dostave svakog preglednika (odmah, satni sažetak, dnevni sažetak) postavlja se na njegovom vlastitom profilu. Pogledajte [Obavijesti o odobrenjima](#approval-notifications).

### Statistika

Samo za čitanje. Ukupan broj izvođenja, vremenska oznaka posljednjeg izvođenja i ID najnovijeg komentara koji je agent napisao (ako postoji).

### Spremanje

Kliknite **Save agent**. Stranica vas vraća na popis agenata. Novi agenti su odmah podobni za primanje okidača u dry-run načinu.

### Kasnije uređivanje

Svaki redak na stranici popisa agenata nudi radnje po agentu: **Edit**, **Clone**, **Runs**, **Replays**, **Test run**, **Analytics**, **Approvals** i **Delete**. Uređivanje agenta ne utječe retroaktivno na već zabilježena izvođenja - povijest je sačuvana. Snimke za repliku također zamrzavaju konfiguraciju agenta u trenutku pokretanja replike, tako da rezultati spremljene replike ostaju reproducirivi čak i nakon što uređite upit.
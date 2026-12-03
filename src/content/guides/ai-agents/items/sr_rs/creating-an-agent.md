Sa [stranice AI Agents](https://fastcomments.com/auth/my-account/ai-agents) možete kreirati agenta na dva načina:

- **Iz šablona.** Kliknite na **Browse templates** i izaberite jedan od četiri ugrađena početna agenta. Formular će biti unapred popunjen, a status agenta je **Dry Run**. Pogledajte [Starter Templates](#starter-templates).
- **Ispočetka.** Kliknite na **Create new agent**. Formular će biti prazan.

U oba slučaja, isti formular za izmenu koristite kasnije za čuvanje i uređivanje. Ova stranica prolazi kroz formular od vrha do dna.

### Osnovno

- **Interni naziv.** Kratak identifikator koji se koristi samo u admin kontrolnim tablama (istorija pokretanja, analitika, evidencije revizije). Mala slova sa donjim crticama dobro funkcionišu: `moderator`, `welcome_greeter`. Ako je interni naziv šablona već zauzet, formular automatski dodaje sufiks (`tos_enforcer_2` itd.).
- **Ime za prikaz.** Prikazuje se javno svaki put kada agent objavi komentar. To je ono što vaši čitaoci vide.
- **Status.** Disabled, Dry Run ili Enabled. Novi agenti uvek podrazumevano imaju Dry Run. Pogledajte [Status States](#status-states).

### Model

Agenti uvek rade na najnovijem z.ai GLM modelu. Pogledajte [Choosing a Model](#choosing-a-model).

### Budžet

Opcioni dnevni i mesečni limiti u valuti vašeg naloga, plus lista **Alert thresholds** (podrazumevano 80% i 100%). Pogledajte [Budgets Overview](#budgets-overview) i [Budget Alerts](#budget-alerts).

### Ličnost

**Initial prompt** je sistemski prompt koji definiše ton, ulogu i pravila odlučivanja. Običan tekst, bez sintakse šablona. Pogledajte [Personality and the Initial Prompt](#personality-prompt).

### Kontekst

Sekcija Context ima tri polja za potvrdu, tekstualno polje za smernice i unose za obim:

- Uključi nadređeni komentar i prethodne odgovore u istom nizu.
- Uključi faktor poverenja komentatora, starost naloga, istoriju banovanja i nedavne komentare.
- Uključi naslov stranice, podnaslov, opis i meta oznake.
- Opcioni tekstualni blok **Community guidelines** koji se dodaje na početak svakog prompta.
- **Restrict to specific pages** - lista dozvoljenih URL šablona (jedan po redu). Prazno znači za celog zakupca.
- **Restrict to specific locales** - lista dozvoljenih lokaliteta putem dvolističkog birača. Prazno znači svi lokaliteti.

Više konteksta daje bolje odluke, ali povećava trošak tokena po pokretanju. Pogledajte [Context Options](#context-options), [Community Guidelines](#community-guidelines) i [Scope: URL and Locale Filters](#scope-url-locale).

### Okidači

Izaberite najmanje jedan događaj sa liste. Za okidače po pragu glasova i po broju prijava takođe morate postaviti prag. Opciono polje **Delay before running** odlaže izvršavanje nakon što se okidač aktivira (korisno za pragove prijava gde se glasovi još uvek stabilizuju). Pogledajte [Trigger Events Overview](#triggers-overview) i [Deferred Triggers](#trigger-deferred-delay).

### Dozvoljeni pozivi alata

Štiklirajte **Allow any tool calls** da izložite kompletan palet alata. U suprotnom, štiklirajte konkretne alate koje agent sme da koristi - nedozvoljeni alati se uklanjaju iz palete modela i odbijaju u trenutku izvršavanja. Pod-sekcija **Ban options** čuvari destruktivne varijante banovanja (brisanje svih komentara, banovanje po IP-u) iza eksplicitnih odobrenja. Pogledajte [Allowed Tool Calls Overview](#tools-overview) i [Tool: ban_user](#tool-ban-user).

### Odobrenja

Štiklirajte radnje koje mora odobriti čovek pre nego što ih agent izvrši. Odobrenja se odnose samo na alate koje agent sme da pozove; nedozvoljeni alati se odmah odbijaju. U EU regionu, **ban_user** je zaključan uključen prema Članu 17 Akta o digitalnim uslugama. Pogledajte [Approval Workflow](#approval-workflow) i [EU DSA Article 17 Compliance](#eu-dsa-compliance).

### Obaveštenja o odobrenjima

Ako su odobrenja omogućena, izaberite ko će dobiti imejl:

- **Svi administratori i moderatori** - vlasnici naloga, super administratori i admini moderatori komentara.
- **Konkretni korisnici** - ručno izabrani iz dvolističkog birača.

Individualna učestalost dostave svakog pregledaoca (odmah, dnevni zbir, mesečni zbir) podešava se na njegovom sopstvenom profilu. Pogledajte [Approval Notifications](#approval-notifications).

### Statistika

Samo za čitanje. Ukupan broj pokretanja, vremenska oznaka poslednjeg pokretanja i ID najnovijeg komentara koji je agent napisao (ako postoji).

### Čuvanje

Kliknite na **Save agent**. Stranica vas vraća na listu agenata. Novi agenti su odmah podobni za primanje okidača u dry-run režimu.

### Kasnije uređivanje

Svaki red na stranici liste agenata nudi radnje po agentu: **Edit**, **Clone**, **Runs**, **Replays**, **Test run**, **Analytics**, **Approvals** i **Delete**. Uređivanje agenta ne utiče retroaktivno na već zabeležena pokretanja - istorija se čuva. Snimci za ponavljanje (replay) takođe zamrzavaju konfiguraciju agenta u trenutku početka ponavljanja, tako da rezultati sačuvanog ponavljanja ostaju reproduktivni čak i nakon što izmenite prompt.
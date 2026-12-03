Sa [stranice AI Agents](https://fastcomments.com/auth/my-account/ai-agents) možete kreirati agenta na dva načina:

- **Iz šablona.** Kliknite **Browse templates** i izaberite jedan od četiri ugrađena početna agenta. Forma se otvara popunjena, a status agenta je **Dry Run**. Vidite [Starter Templates](#starter-templates).
- **Od nule.** Kliknite **Create new agent**. Forma se otvara prazna.

U oba slučaja, istu formu za uređivanje koristite za čuvanje i kasnije izmene. Ova stranica prolazi kroz formu od vrha do dna.

### Osnovno

- **Interni naziv.** Kratak identifikator koji se koristi samo u admin kontrolnim tablama (istorija izvršavanja, analitika, audit logovi). Dobro funkcionišu mala slova sa donjim crtama: `moderator`, `welcome_greeter`. Ako je interni naziv šablona već zauzet, forma automatski dodaje sufiks (`tos_enforcer_2` itd.).
- **Ime za prikaz.** Prikazuje se javno svaki put kada agent objavi komentar. To je ono što vaši čitaoci vide.
- **Status.** Disabled, Dry Run ili Enabled. Novi agenti uvek podrazumevano imaju Dry Run. Vidite [Status States](#status-states).

### Model

Agenti uvek rade na najnovijem z.ai GLM modelu. Vidite [Choosing a Model](#choosing-a-model).

### Budžet

Opcioni dnevni i mesečni limiti u valuti vašeg naloga, plus lista **Alert thresholds** (podrazumevano 80% i 100%). Vidite [Budgets Overview](#budgets-overview) i [Budget Alerts](#budget-alerts).

### Ličnost

**Initial prompt** je sistemski prompt koji definiše ton, ulogu i pravila odlučivanja. Običan tekst, bez sintakse šablona. Vidite [Personality and the Initial Prompt](#personality-prompt).

### Kontekst

Sekcija Context ima tri polja za potvrdu, tekstualno polje za smernice i inpute za opseg:

- Uključi nadređeni komentar i prethodne odgovore u istom thread-u.
- Uključi trust faktor komentatora, starost naloga, istoriju banovanja i nedavne komentare.
- Uključi naslov stranice, podnaslov, opis i meta tagove.
- Opcioni tekstualni blok **Community guidelines** koji se dodaje na početak svakog prompta.
- **Restrict to specific pages** - allowlist URL šablona (jedan po redu). Prazno znači za ceo tenant.
- **Restrict to specific locales** - allowlist lokalizacija putem dual-list picker-a. Prazno znači sve lokalizacije.

Više konteksta daje bolje odluke, ali povećava trošak tokena po izvršavanju. Vidite [Context Options](#context-options), [Community Guidelines](#community-guidelines) i [Scope: URL and Locale Filters](#scope-url-locale).

### Okidači

Izaberite najmanje jedan događaj sa liste. Za okidače po broju glasova i broju prijava morate takođe postaviti prag. Opciono polje **Delay before running** odlaže izvršavanje nakon što se okidač aktivira (korisno za pragove prijava gde se glasovi još uvek stabilizuju). Vidite [Trigger Events Overview](#triggers-overview) i [Deferred Triggers](#trigger-deferred-delay).

### Dozvoljeni pozivi alata

Štiklirajte **Allow any tool calls** da izložite celu paletu alata. U suprotnom štiklirajte konkretne alate koje agent sme da koristi - nedozvoljeni alati se uklanjaju iz palete modela i odbijaju se u trenutku poziva. Pod-sekcija **Ban options** ograničava destruktivne varijante banovanja (delete-all-comments, ban-by-IP) iza eksplicitnih odobrenja. Vidite [Allowed Tool Calls Overview](#tools-overview) i [Tool: ban_user](#tool-ban-user).

### Odobrenja

Štiklirajte akcije koje mora odobriti čovek pre nego što ih agent izvrši. Odobrenja važe samo za alate koje agent sme da pozove; nedozvoljeni alati se odmah odbijaju. U EU regionu, **ban_user** je zaključan uključen zbog Člana 17. Akta o digitalnim uslugama. Vidite [Approval Workflow](#approval-workflow) i [EU DSA Article 17 Compliance](#eu-dsa-compliance).

### Obaveštenja o odobrenjima

Ako su odobrenja omogućena, izaberite ko se obaveštava mejlom:

- **All admins and moderators** - vlasnici naloga, super admini i admini moderatora komentara.
- **Specific users** - ručno izabrani iz dual-list picker-a.

Individualna učestalost dostave svakog pregledaoca (odmah, dnevni sažetak, mesečni sažetak) podešava se na njegovom profilu. Vidite [Approval Notifications](#approval-notifications).

### Statistika

Samo za čitanje. Ukupan broj izvršavanja, vreme poslednjeg izvršavanja i ID najnovijeg komentara koji je agent napisao (ako postoji).

### Čuvanje

Kliknite **Save agent**. Stranica vas vraća na listu agenata. Novi agenti su odmah podobni za primanje okidača u dry-run režimu.

### Kasnije uređivanje

Svaki red na stranici liste agenata nudi akcije po agentu: **Edit**, **Clone**, **Runs**, **Replays**, **Test run**, **Analytics**, **Approvals** i **Delete**. Uređivanje agenta ne utiče retroaktivno na već zabeležena izvršavanja - istorija se čuva. Snapshot-i replay-a takođe zamrzavaju konfiguraciju agenta u trenutku pokretanja replay-a, tako da rezultati sačuvanog replay-a ostaju reproduktivni čak i nakon što izmenite prompt.
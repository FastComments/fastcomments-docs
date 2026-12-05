Sa [stranice AI Agents](https://fastcomments.com/auth/my-account/ai-agents) možete kreirati agenta na dva načina:

- **Iz šablona.** Kliknite na **Browse templates** i izaberite jedan od četiri ugrađena početna agenta. Formular se otvara popunjen, a status agenta je **Dry Run**. Pogledajte [Starter Templates](#starter-templates).
- **Isprva.** Kliknite na **Create new agent**. Formular se otvara prazan.

U oba slučaja, isti formular za uređivanje koristite za čuvanje i naknadno uređivanje. Ova stranica prolazi kroz formular od vrha do dna.

### Osnove

- **Internal name.** Kratki identifikator koji se koristi samo u admin kontrolnim tablama (istorija izvršavanja, analitika, audit logovi). Malim slovima sa donjim crtama dobro funkcioniše: `moderator`, `welcome_greeter`. Ako je interni naziv šablona već zauzet, formular automatski dodaje sufiks (`tos_enforcer_2`, itd.).
- **Display name.** Prikazuje se javno svaki put kada agent objavi komentar. To je ono što vaši čitaoci vide.
- **Status.** Disabled, Dry Run ili Enabled. Novi agenti uvek podrazumevano imaju Dry Run. Pogledajte [Status States](#status-states).

### Model

Agenti podrazumevano rade na najnovijem z.ai GLM modelu, ili na najnovijem DeepSeek modelu ako izaberete **DeepSeek (latest)**. Pogledajte [Choosing a Model](#choosing-a-model).

### Budžet

Opcioni dnevni i mesečni limiti u valuti vašeg naloga, plus lista **Alert thresholds** (podrazumevano 80% i 100%). Pogledajte [Budgets Overview](#budgets-overview) i [Budget Alerts](#budget-alerts).

### Ličnost

**Initial prompt** je sistemski prompt koji definiše ton, ulogu i pravila odlučivanja. Običan tekst, bez sintakse šablona. Pogledajte [Personality and the Initial Prompt](#personality-prompt).

### Kontekst

Sekcija Context ima tri polja za potvrdu, tekstualno polje za smernice i unose za opseg:

- Uključi nadređeni komentar i prethodne odgovore u istom nizu.
- Uključi faktor poverenja komentatora, starost naloga, istoriju banovanja i nedavne komentare.
- Uključi naslov stranice, podnaslov, opis i meta oznake.
- Opcioni tekstualni blok **Community guidelines** koji se dodaje na početak svakog prompta.
- **Restrict to specific pages** - lista dozvoljenih URL šablona (jedan po redu). Prazno znači za ceo tenant.
- **Restrict to specific locales** - lista dozvoljenih lokaliteta putem dvostruke liste. Prazno znači svaki lokalitet.

Više konteksta daje bolje odluke, ali povećava trošak tokena po izvršavanju. Pogledajte [Context Options](#context-options), [Community Guidelines](#community-guidelines) i [Scope: URL and Locale Filters](#scope-url-locale).

### Okidači

Izaberite najmanje jedan događaj sa liste. Za okidače po pragu glasova i pragu prijava takođe morate postaviti prag. Opciono polje **Delay before running** odlaže izvršavanje nakon što se okidač aktivira (korisno za pragove prijava kada se glasovi još uvek izjednačavaju). Pogledajte [Trigger Events Overview](#triggers-overview) i [Deferred Triggers](#trigger-deferred-delay).

### Dozvoljeni pozivi alata

Štiklirajte **Allow any tool calls** da biste omogućili celu paletu alata. U suprotnom, štiklirajte konkretne alate koje agent sme da koristi - nedozvoljeni alati se uklanjaju iz palete modela i odbijaju u trenutku poziva. Pod-sekcija **Ban options** ograničava destruktivne varijante banovanja (delete-all-comments, ban-by-IP) iza eksplicitnih odobrenja. Pogledajte [Allowed Tool Calls Overview](#tools-overview) i [Tool: ban_user](#tool-ban-user).

### Odobrenja

Štiklirajte radnje koje mora odobriti čovek pre nego što ih agent izvrši. Odobrenja se odnose samo na alate koje agent sme da pozove; nedozvoljeni alati se odmah odbijaju. U EU regionu, **ban_user** je zaključan uključen prema Članu 17 Akta o digitalnim uslugama. Pogledajte [Approval Workflow](#approval-workflow) i [EU DSA Article 17 Compliance](#eu-dsa-compliance).

### Obaveštenja o odobrenjima

Ako su odobrenja omogućena, izaberite ko se obaveštava imejlom:

- **All admins and moderators** - vlasnici naloga, super admini i admini moderatora komentara.
- **Specific users** - ručno izabrani iz dvostruke liste.

Individualna učestalost dostave svakog recenzenta (odmah, dnevni zbir, dnevni zbir) podešava se na njegovom profilu. Pogledajte [Approval Notifications](#approval-notifications).

### Statistika

Samo za čitanje. Ukupan broj izvršavanja, vreme poslednjeg izvršavanja i ID najnovijeg komentara koji je agent napisao (ako postoji).

### Čuvanje

Kliknite na **Save agent**. Stranica vas vraća na listu agenata. Novi agenti su odmah podobni za primanje okidača u dry-run režimu.

### Naknadno uređivanje

Svaki red na stranici liste agenata nudi radnje po agentu: **Edit**, **Clone**, **Runs**, **Replays**, **Test run**, **Analytics**, **Approvals** i **Delete**. Uređivanje agenta ne utiče retroaktivno na već zabeležena izvršavanja - istorija se čuva. Snimci za replay takođe zamrzavaju konfiguraciju agenta u trenutku pokretanja replay-a, tako da rezultati sačuvanog replay-a ostaju reproduktivni čak i nakon što izmenite prompt.
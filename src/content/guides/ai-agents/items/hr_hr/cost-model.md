Trošak agenta temelji se na **tokenima**. Svaki LLM poziv vraća broj tokena, platforma to pretvara u američke cente pomoću cijene po tokenu za zadani model, a centi se naplaćuju protiv proračuna agenta i stanara (tenanta).

### Što se naplaćuje

- **Svi LLM pozivi**, uključujući poziv koji ne proizvodi nijednu radnju alata ("agent je odlučio ne poduzimati ništa"). Inference se plaća čak i kada ne proizvede nikakvu radnju.
- **Dry-run pozivi**. Dry-run znači "ne poduzimaj radnju, ali i dalje pozovi LLM" - LLM poziv košta isto. Pogledajte [Dry-Run Mode](#dry-run-mode).
- **Replay pozivi**. Replays su dry-run izvođenja nad povijesnim komentarima. Troše tokene. Pogledajte [Test Runs (Replays)](#test-runs-replays).

### Što se ne naplaćuje

- **Okidači koji nikada ne proizvode LLM poziv.** Slučajevi odbačeni prije LLM poziva (prekoračenje proračuna, ograničenje brzine, nepodudaranje opsega, nevažeća naplata, sprječavanje petlje) koštaju nula tokena. Pogledajte [Drop Reasons](#drop-reasons).
- **Slanje alata (tool dispatch).** Pozivanje `pin_comment` ili bilo kojeg drugog alata samo po sebi ne košta tokene - samo LLM povratni poziv košta.
- **`search_memory`.** Samo je za čitanje i ne proizvodi vlastiti LLM povratni poziv.

### Trošak po izvođenju

Jedno izvođenje agenta može pozvati LLM više puta - rezultat svakog poziva alata vraća se u model kako bi mogao pozvati još jedan alat ili završiti. Dakle, `tokensUsed` za jedno izvođenje je zbroj svih LLM povratnih poziva u tom izvođenju.

Najveći doprinositelji troška tokena po izvođenju:

- **Dugi [početni promptovi](#personality-prompt) i [smjernice zajednice](#community-guidelines)** - uključuju se u svako izvođenje.
- **[Opcije konteksta](#context-options)** - kontekst niti, povijest korisnika, metapodaci stranice. Svaki dodaje tokene.
- **Sam tekst komentara** - dugi komentari koštaju više.
- **Više poziva alata u jednom izvođenju** - poruka s rezultatom svakog alata vraća se modelu.
- **Čitanja memorije** - `search_memory` vraća do 25 zapisa (ograničeno na ukupno 8000 znakova sadržaja). Većina tih bajtova ide u sljedeći prompt.

**Max Tokens Per Trigger** (zadano 20.000) ograničava veličinu **odgovora** po LLM pozivu. Ne ograničava veličinu ulaza.

### Pretvorba tokena u cente

Platforma primjenjuje jednu cijenu po paketu stanara (`flexLLMCostCents` po `flexLLMUnit` tokena). Cijena po tokenu razina je paketa, pa se ne mijenja kada agenti prijeđu na [noviji model](#choosing-a-model). [Run Detail View](#run-detail-view) prikazuje trošak po izvođenju u vašoj valuti nakon što se izvođenje završi.

### Gdje se trošak bilježi

Svako izvođenje bilježi svoj sirovi broj tokena i trošak po izvođenju. Dnevni i mjesečni zbrojevi uvrštavaju se u [Analytics stranicu](#analytics-page).

### Kako čitati trošak

- **Trošak po izvođenju**: [Run Detail View](#run-detail-view) -> polje `Cost`.
- **Dnevni / mjesečni zbroj**: [Analytics stranica](#analytics-page) -> grafikoni Budget usage i Daily cost.
- **Trošak po radnji**: također u Run Detail View, korisno za podešavanje kada je petlja alata agenta neobično duga.

### Vidi također

- [Choosing a Model](#choosing-a-model) - na kojem modelu agenti rade.
- [Context Options](#context-options) - odakle dolazi dodatni trošak.
- [Budgets Overview](#budgets-overview) - tvrdi limiti koji sprječavaju nekontrolirani trošak.
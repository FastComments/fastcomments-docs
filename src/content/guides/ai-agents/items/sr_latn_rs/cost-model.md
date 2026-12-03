Trošak agenta se obračunava **po tokenima**. Svaki LLM poziv vraća broj tokena, platforma to pretvara u USD cente koristeći cenu po tokenu za dati model, a centi se naplaćuju iz budžeta agenta i tenanta.

### Šta se naplaćuje

- **Svi LLM pozivi**, uključujući poziv koji ne proizvodi nijednu tool akciju ("agent je odlučio da ne radi ništa"). Inference se plaća čak i kada ne proizvede nikakvu akciju.
- **Dry-run pozivi**. Dry-run znači "ne deluj, ali i dalje pozovi LLM" - LLM poziv košta isto. Videti [Dry-Run Mode](#dry-run-mode).
- **Replay pozivi**. Replays su dry-run izvršavanja nad istorijskim komentarima. Troše tokene. Videti [Test Runs (Replays)](#test-runs-replays).

### Šta se ne naplaćuje

- **Okidači koji nikada ne proizvode LLM poziv.** Slučajevi odbijeni pre LLM poziva (prekoračen budžeta, rate limit, nepoklapanje opsega, nevažeća naplata, sprečavanje petlje) ne koštaju nijedan token. Videti [Drop Reasons](#drop-reasons).
- **Tool dispatch.** Pozivanje `pin_comment` ili bilo kog drugog tool-a samo po sebi ne košta tokene - samo LLM round-trip košta.
- **`search_memory`.** Read-only je i ne proizvodi svoj LLM round-trip.

### Trošak po izvršavanju

Jedno izvršavanje agenta može pozvati LLM više puta - rezultat svakog tool poziva se vraća modelu kako bi on ili pozvao sledeći tool ili završio. Zato je `tokensUsed` na jednom izvršavanju zbir svih LLM round-trip-ova u tom izvršavanju.

Najveći doprinosioci trošku tokena po izvršavanju:

- **Dugi [initial prompts](#personality-prompt) i [community guidelines](#community-guidelines)** - idu u svako izvršavanje.
- **[Context options](#context-options)** - kontekst thread-a, istorija korisnika, metadata stranice. Svako dodaje tokene.
- **Sam tekst komentara** - dugi komentari koštaju više.
- **Više tool poziva u jednom izvršavanju** - rezultat svakog tool-a se šalje nazad modelu.
- **Čitanja memorije** - `search_memory` vraća do 25 zapisa (ograničeno na ukupno 8000 karaktera sadržaja). Većina tih bajtova ide u sledeći prompt.

**Max Tokens Per Trigger** (podrazumevano 20.000) ograničava veličinu **odgovora** po LLM pozivu. Ne ograničava veličinu ulaza.

### Konverzija tokena u cente

Platforma primenjuje jednu cenu po tenant paketu (`flexLLMCostCents` po `flexLLMUnit` tokena). Cena po tokenu je na nivou paketa, tako da se ne menja kada agenti pređu na [noviji model](#choosing-a-model). [Run Detail View](#run-detail-view) prikazuje trošak po izvršavanju u vašoj valuti kada se izvršavanje završi.

### Gde se trošak beleži

Svako izvršavanje beleži svoj sirovi broj tokena i trošak po izvršavanju. Dnevni i mesečni zbirovi se grupišu na [Analytics stranici](#analytics-page).

### Kako čitati trošak

- **Trošak po izvršavanju**: [Run Detail View](#run-detail-view) -> polje `Cost`.
- **Dnevni / mesečni zbir**: [Analytics stranica](#analytics-page) -> grafikoni Budget usage i Daily cost.
- **Trošak po akciji**: takođe na Run Detail View, korisno za podešavanje kada je tool-petlja agenta neobično duga.

### Videti takođe

- [Choosing a Model](#choosing-a-model) - na kom modelu agenti rade.
- [Context Options](#context-options) - odakle dolazi dodatni trošak.
- [Budgets Overview](#budgets-overview) - čvrsta ograničenja koja sprečavaju nekontrolisani trošak.
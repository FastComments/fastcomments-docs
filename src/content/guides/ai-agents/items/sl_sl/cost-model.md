Strošek agenta temelji na **žetonih (tokens)**. Vsak klic LLM vrne število žetonov, platforma to pretvori v ameriške cente glede na ceno modela na žeton, centi pa se obračunajo proti proračunom agenta in najemnika (tenant).

### Kaj se obračuna

- **Vsi klici LLM**, vključno s klicem, ki ne proizvede nobenega dejanja orodja ("agent se je odločil, da ne naredi ničesar"). Sklepanje (inference) se plača tudi, ko ni nobenega dejanja.
- **Klici v načinu suhega zagona (dry-run)**. Suhi zagon pomeni "ne ukrepaj, ampak vseeno pokliči LLM" - klic LLM stane enako. Glejte [Način suhega zagona](#dry-run-mode).
- **Klici predvajanja (replay)**. Predvajanja so suhi zagoni nad zgodovinskimi komentarji. Stanejo žetone. Glejte [Testni zagoni (predvajanja)](#test-runs-replays).

### Kaj se ne obračuna

- **Sprožilci (triggers), ki nikoli ne proizvedejo klica LLM.** Primeri, opuščeni pred LLM (prekoračen proračun, omejitev hitrosti, neujemanje obsega, neveljavna obračunavanja, preprečevanje zank) ne stanejo nobenega žetona. Glejte [Razlogi za opustitev](#drop-reasons).
- **Odpošiljanje orodij.** Klic `pin_comment` ali katerega koli drugega orodja sam po sebi ne stane žetonov - le povratni krog LLM stane.
- **`search_memory`.** Ta je samo za branje in ne proizvede lastnega povratnega kroga LLM.

### Strošek na zagon

En sam zagon agenta lahko večkrat pokliče LLM - rezultat vsakega klica orodja se vrne v model, da lahko ta pokliče drugo orodje ali zaključi. Torej je `tokensUsed` na zagonu vsota vseh povratnih krogov LLM v tem zagonu.

Največji prispevki k strošku žetonov na zagon:

- **Dolgi [začetni pozivi](#personality-prompt) in [smernice skupnosti](#community-guidelines)** - vključeni so v vsak zagon.
- **[Možnosti konteksta](#context-options)** - kontekst niti, zgodovina uporabnika, metapodatki strani. Vsak dodaja žetone.
- **Samo besedilo komentarja** - dolgi komentarji stanejo več.
- **Več klicev orodij v enem zagonu** - sporočilo z rezultatom vsakega orodja se pošlje nazaj modelu.
- **Branje spomina** - `search_memory` vrne do 25 zapisov (omejeno na 8000 znakov skupne vsebine). Večina teh bajtov gre v naslednji poziv.

**Max Tokens Per Trigger** (privzeto 20.000) omejuje velikost **odgovora** na klic LLM. Ne omejuje velikosti vnosa.

### Pretvorba žetonov v cente

Platforma uporablja enotno ceno na paket najemnika (`flexLLMCostCents` na `flexLLMUnit` žetonov). Cena na žeton je na ravni paketa, zato se ne spremeni, ko agenti preidejo na [novejši model](#choosing-a-model). [Pogled podrobnosti zagona](#run-detail-view) prikaže strošek na zagon v vaši valuti, ko se zagon zaključi.

### Kje se strošek beleži

Vsak zagon beleži svoje surovo število žetonov in strošek na zagon. Dnevne in mesečne vsote se zbirajo na [strani Analitika](#analytics-page).

### Kako prebrati strošek

- **Strošek na zagon**: [Pogled podrobnosti zagona](#run-detail-view) -> polje `Cost`.
- **Dnevna / mesečna agregacija**: [stran Analitika](#analytics-page) -> grafikon porabe proračuna in dnevnega stroška.
- **Strošek na dejanje**: prav tako na Pogledu podrobnosti zagona, uporaben za nastavljanje, ko je zanka orodij agenta nenavadno dolga.

### Glejte tudi

- [Izbira modela](#choosing-a-model) - na katerem modelu agenti delujejo.
- [Možnosti konteksta](#context-options) - od kod prihaja dodaten strošek.
- [Pregled proračunov](#budgets-overview) - trde omejitve, ki preprečujejo nekontrolirane stroške.
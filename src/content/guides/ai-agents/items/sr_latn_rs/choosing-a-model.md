Svi agenti rade na najnovijem z.ai GLM modelu, prikazanom kao **z.ai GLM (latest)** u sekciji **Model** obrasca za uređivanje. Nema ničega što treba izabrati ili ažurirati.

### Kako se biraju novi modeli

FastComments svakodnevno proverava da li je izašla nova GLM verzija. Nova verzija se prvo testira, uključujući odluke o spamu i pozive alata, i agenti na nju prelaze tek kada prođe testiranje. Vaši promptovi, alati i budžeti ostaju isti.

Ako je najnoviji model preopterećen, izvršavanje može da se vrati na prethodnu GLM verziju umesto da ne uspe.

### Cena

Cena po tokenu zavisi od vašeg plana, a ne od verzije modela. [Limiti budžeta](#budgets-overview) agenta izraženi su u valuti vašeg naloga, a stranica [Run History](#run-history) prikazuje cenu po izvršavanju kada se ono završi.

### Tokeni po izvršavanju

Potrošnja tokena u odgovoru modela beleži se pri svakom okidanju kao **tokensUsed**. Uključena je u webhook sadržaje `trigger.succeeded` i `trigger.failed` (vidi [Webhook Payloads](#webhook-payloads)) i prikazuje se u [Run Detail View](#run-detail-view). Količina zavisi od:

- Koliko [Konteksta](#context-options) uključujete - kontekst niti, istorija korisnika i metapodaci stranice svi dodaju tokene.
- Koliko dugi su vaš [Početni prompt](#personality-prompt) i [Smernice zajednice](#community-guidelines).
- Koliko alata agent pozove u jednom izvršavanju (svaki poziv alata i njegov rezultat prolaze kroz model u oba smera).

**Max Tokens Per Trigger** (podrazumevano 20.000) je gornja granica po izvršavanju, podešava se po agentu.

Istorija izvršavanja i analitika čuvaju brojeve tokena i cene zabeležene u trenutku izvršavanja, tako da se ne menjaju kada se preuzme novi model.
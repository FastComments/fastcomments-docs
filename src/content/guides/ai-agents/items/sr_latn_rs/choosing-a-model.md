Izaberite model u sekciji **Model** forme za izmenu:

- **z.ai GLM (latest)**, podrazumevani, radi na najnovijem z.ai GLM modelu.
- **DeepSeek (latest)** radi na najnovijem DeepSeek Flash modelu. Obično je brži, i u našim testovima odluka o moderaciji pokazao je podjednako dobre rezultate kao GLM.

Oba hostuje DeepInfra, koji ne trenira na vašim podacima. Nema ničega što treba održavati ažurnim.

### Kako se uvode novi modeli

FastComments svakodnevno proverava nova GLM i DeepSeek izdanja. Nova verzija se prvo testira, uključujući odluke o spamu i pozive alata, i agenti na nju prelaze tek kada je prođe. Vaši promptovi, alati i budžeti ostaju isti.

Ako je model preopterećen, izvršavanje može preći na drugi model umesto da padne: prethodna GLM verzija za GLM agente, i najnoviji GLM za DeepSeek agente.

### Cena

Cena po tokenu zavisi od vašeg plana, a ne od verzije modela. [Limiti budžeta](#budgets-overview) agenta izraženi su u valuti vašeg naloga, a stranica [Run History](#run-history) prikazuje cenu po izvršavanju kada se ono završi.

### Tokeni po izvršavanju

Potrošnja tokena odgovora modela se beleži pri svakom okidanju kao **tokensUsed**. Uključena je u `trigger.succeeded` i `trigger.failed` webhook sadržaje (vidi [Webhook Payloads](#webhook-payloads)) i prikazana je u [Run Detail View](#run-detail-view). Količina zavisi od:

- Koliko [Konteksta](#context-options) uključujete - kontekst niti, istorija korisnika i metapodaci stranice sve dodaju tokene.
- Koliko su dugi vaš [Inicijalni prompt](#personality-prompt) i [Smernice zajednice](#community-guidelines).
- Koliko alata agent poziva u jednom izvršavanju (svaki poziv alata i njegov rezultat prolaze kroz model u oba smera).

**Max Tokens Per Trigger** (podrazumevano 20.000) je gornja granica po izvršavanju, postavlja se po agentu.

Istorija izvršavanja i analitika čuvaju brojeve tokena i cene zabeležene u trenutku izvršavanja, tako da se ne menjaju kada se uvede novi model.
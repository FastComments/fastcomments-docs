Odaberite model u odjeljku **Model** obrasca za uređivanje:

- **z.ai GLM (latest)**, zadani, radi na najnovijem z.ai GLM modelu.
- **DeepSeek (latest)** radi na najnovijem DeepSeek Flash modelu. Obično je brži, a u našim testovima odluka o moderiranju pokazao se jednako dobrim kao GLM.

Oba hostuje DeepInfra, koji ne trenira na vašim podacima. Nema ničega što treba održavati ažurnim.

### Kako se uvode novi modeli

FastComments svaki dan provjerava postoje li nova GLM i DeepSeek izdanja. Nova verzija se prvo testira, uključujući odluke o spamu i pozive alata, a agenti na nju prelaze tek kad je prođe. Vaši promptovi, alati i budžeti ostaju isti.

Ako je model preopterećen, izvođenje može pasti na drugi model umjesto da padne: prethodnu GLM verziju za GLM agente, a najnoviji GLM za DeepSeek agente.

### Cijena

Cijena po tokenu ovisi o vašem planu, a ne o verziji modela. [Gornje granice budžeta](#budgets-overview) agenta izražene su u valuti vašeg računa, a stranica [Run History](#run-history) prikazuje cijenu po izvođenju nakon što se izvođenje završi.

### Tokeni po izvođenju

Potrošnja tokena odgovora modela bilježi se pri svakom okidanju kao **tokensUsed**. Uključena je u webhook sadržaje `trigger.succeeded` i `trigger.failed` (vidi [Webhook Payloads](#webhook-payloads)) i prikazuje se u [Run Detail View](#run-detail-view). Količina ovisi o:

- Koliko [Konteksta](#context-options) uključujete - kontekst niti, povijest korisnika i metapodaci stranice svi dodaju tokene.
- Koliko su dugi vaš [Početni prompt](#personality-prompt) i [Smjernice zajednice](#community-guidelines).
- Koliko alata agent pozove u jednom izvođenju (svaki poziv alata i njegov rezultat prolaze kroz model u oba smjera).

**Max Tokens Per Trigger** (zadano 20.000) je gornja granica po izvođenju, postavljena po agentu.

Povijest izvođenja i analitika čuvaju brojke tokena i cijene zabilježene u trenutku izvođenja, pa se ne mijenjaju kada se uvede novi model.
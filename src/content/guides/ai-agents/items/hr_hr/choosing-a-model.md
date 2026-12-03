Svi agenti rade na najnovijem z.ai GLM modelu, prikazanom kao **z.ai GLM (latest)** u odjeljku **Model** obrasca za uređivanje. Nema ništa za odabrati niti ažurirati.

### Kako se biraju novi modeli

FastComments svaki dan provjerava postoji li novo GLM izdanje. Nova verzija se prvo testira, uključujući odluke o spamu i pozive alata, a agenti na nju prelaze tek kada prođe test. Vaši promptovi, alati i budžeti ostaju isti.

Ako je najnoviji model preopterećen, izvođenje može pasti na prethodnu GLM verziju umjesto da ne uspije.

### Cijena

Cijena po tokenu ovisi o vašem planu, a ne o verziji modela. [Gornje granice budžeta](#budgets-overview) agenta izražene su u valuti vašeg računa, a stranica [Run History](#run-history) prikazuje trošak po izvođenju nakon što se izvođenje završi.

### Tokeni po izvođenju

Upotreba tokena u odgovoru modela bilježi se pri svakom okidanju kao **tokensUsed**. Uključena je u webhook payload-ove `trigger.succeeded` i `trigger.failed` (vidi [Webhook Payloads](#webhook-payloads)) te se prikazuje u [Run Detail View](#run-detail-view). Količina ovisi o:

- Koliko [Konteksta](#context-options) uključite - kontekst niti, povijest korisnika i metapodaci stranice svi dodaju tokene.
- Koliko dugo su vaši [Početni prompt](#personality-prompt) i [Smjernice zajednice](#community-guidelines).
- Koliko alata agent pozove u jednom izvođenju (svaki poziv alata i njegov rezultat prolaze kroz model u oba smjera).

**Max Tokens Per Trigger** (zadano 20.000) je gornja granica po izvođenju, postavljena po agentu.

Povijest izvođenja i analitika čuvaju brojeve tokena i troškova zabilježene u trenutku izvođenja, pa se ne mijenjaju kada se preuzme novi model.
Izberite model v razdelku **Model** urejevalnega obrazca:

- **z.ai GLM (latest)**, privzeti, deluje na najnovejšem modelu z.ai GLM.
- **DeepSeek (latest)** deluje na najnovejšem modelu DeepSeek Flash. Običajno je hitrejši in se je v naših testih odločitev moderacije izkazal enako dobro kot GLM.

Obe gosti DeepInfra, ki se z vašimi podatki ne uči. Ničesar ni treba posodabljati.

### Kako se sprejmejo novi modeli

FastComments vsak dan preverja nove izdaje GLM in DeepSeek. Nova različica se najprej testira, vključno z odločitvami o spamu in klici orodij, agenti pa nanjo preidejo šele, ko uspe. Vaši pozivi, orodja in proračuni ostanejo enaki.

Če je model preobremenjen, se lahko zagon namesto odpovedi preusmeri na drugega: na prejšnjo različico GLM za GLM agente in na najnovejši GLM za DeepSeek agente.

### Stroški

Cena na žeton je odvisna od vašega paketa, ne od različice modela. [Omejitve proračuna](#budgets-overview) agenta so izražene v valuti vašega računa, stran [Run History](#run-history) pa prikaže strošek na zagon, ko se zagon zaključi.

### Žetoni na zagon

Poraba odzivnih žetonov modela se beleži ob vsakem sprožitvi kot **tokensUsed**. Vključena je v vsebini webhookov `trigger.succeeded` in `trigger.failed` (glejte [Webhook Payloads](#webhook-payloads)) in je prikazana v [Run Detail View](#run-detail-view). Količina je odvisna od:

- Količine vključenega [Konteksta](#context-options) – kontekst niti, zgodovina uporabnika in metapodatki strani vsi dodajajo žetone.
- Dolžine vašega [Začetnega poziva](#personality-prompt) in [Smernic skupnosti](#community-guidelines).
- Števila orodij, ki jih agent pokliče v enem zagonu (vsak klic orodja in njegov rezultat gresta skozi model naprej in nazaj).

**Max Tokens Per Trigger** (privzeto 20.000) je zgornja meja na zagon, nastavljena za vsakega agenta posebej.

Zgodovina zagonov in analitika ohranita številke žetonov in stroškov, zabeležene ob času zagona, zato se ne spremenijo, ko se sprejme nov model.
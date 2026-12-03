Vsi agenti delujejo na najnovejšem modelu z.ai GLM, prikazanem kot **z.ai GLM (latest)** v razdelku **Model** obrazca za urejanje. Ničesar ni treba izbrati ali posodabljati.

### Kako se sprejmejo novi modeli

FastComments vsak dan preverja, ali je izšla nova različica GLM. Nova različica se najprej testira, vključno z odločitvami o spamu in klici orodij, agenti pa nanjo preidejo šele, ko uspešno opravi teste. Vaši pozivi, orodja in proračuni ostanejo nespremenjeni.

Če je najnovejši model preobremenjen, se izvedba lahko vrne na prejšnjo različico GLM namesto da spodleti.

### Stroški

Cena na žeton je odvisna od vašega paketa, ne od različice modela. [Omejitve proračuna](#budgets-overview) agenta so izražene v valuti vašega računa, stran [Run History](#run-history) pa prikaže strošek na izvedbo, ko se ta zaključi.

### Žetoni na izvedbo

Poraba odzivnih žetonov modela se beleži ob vsakem sprožitvi kot **tokensUsed**. Vključena je v vsebini webhookov `trigger.succeeded` in `trigger.failed` (glejte [Webhook Payloads](#webhook-payloads)) ter prikazana v [Run Detail View](#run-detail-view). Količina je odvisna od:

- Količine vključenega [konteksta](#context-options) – kontekst niti, zgodovina uporabnika in metapodatki strani vsi dodajajo žetone.
- Dolžine vašega [začetnega poziva](#personality-prompt) in [smernic skupnosti](#community-guidelines).
- Števila orodij, ki jih agent pokliče v eni izvedbi (vsak klic orodja in njegov rezultat gresta skozi model naprej in nazaj).

**Max Tokens Per Trigger** (privzeto 20.000) je zgornja meja na izvedbo, nastavljena za vsakega agenta posebej.

Zgodovina izvedb in analitika ohranita številke žetonov in stroškov, zabeležene ob času izvedbe, zato se ne spremenijo, ko se sprejme nov model.
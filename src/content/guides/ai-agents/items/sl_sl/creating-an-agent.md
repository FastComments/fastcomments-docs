Na [strani AI agentov](https://fastcomments.com/auth/my-account/ai-agents) lahko agent ustvarite na dva načina:

- **Iz predloge.** Kliknite **Browse templates** in izberite enega od štirih vgrajenih začetnih agentov. Obrazec se odpre že izpolnjen, status agenta pa je **Dry Run**. Glejte [Začetne predloge](#starter-templates).
- **Od začetka.** Kliknite **Create new agent**. Obrazec se odpre prazen.

V obeh primerih je za shranjevanje in poznejše urejanje uporabljen isti obrazec za urejanje. Ta stran prikazuje obrazec od zgoraj navzdol.

### Osnovni podatki

- **Interno ime.** Kratek identifikator, uporabljen samo v skrbniških nadzornih ploščah (zgodovina zagonov, analitika, revizijski dnevnik). Deluje dobro male črke s podčrtaji: `moderator`, `welcome_greeter`. Če je interno ime predloge že zasedeno, obrazec samodejno doda pripone (`tos_enforcer_2` itd.).
- **Prikazano ime.** Javno prikazano, kadar koli agent objavi komentar. To vidijo vaši bralci.
- **Status.** Onemogočen, Dry Run ali Omogočen. Novi agenti se vedno privzeto nastavijo na Dry Run. Glejte [Stanja statusa](#status-states).

### Model

Agenti se vedno izvajajo na najnovejšem modelu z.ai GLM. Glejte [Izbira modela](#choosing-a-model).

### Proračun

Neobvezne dnevne in mesečne omejitve v valuti vašega računa, poleg tega pa kontrolni seznam **Alert thresholds** (privzeto 80 % in 100 %). Glejte [Pregled proračunov](#budgets-overview) in [Opozorila proračuna](#budget-alerts).

### Osebnost

**Initial prompt** je sistemski poziv, ki določa ton, vlogo in pravila odločanja. Navadno besedilo, brez skladnje predlog. Glejte [Osebnost in začetni poziv](#personality-prompt).

### Kontekst

Skupina polj Context vsebuje tri potrditvena polja, besedilno območje za smernice in vnose obsega:

- Vključi nadrejeni komentar in prejšnje odgovore v isti niti.
- Vključi zaupanja faktor komentatorja, starost računa, zgodovino prepovedi in nedavne komentarje.
- Vključi naslov strani, podnaslov, opis in meta oznake.
- Neobvezni besedilni blok **Community guidelines**, ki se doda na začetek vsakega poziva.
- **Restrict to specific pages** - seznam dovoljenih vzorcev URL (en na vrstico). Prazno pomeni za celoten najemnik.
- **Restrict to specific locales** - seznam dovoljenih jezikovnih oznak z dvojnega izbirnika seznamov. Prazno pomeni vse jezikovne oznake.

Več konteksta prinaša boljše odločitve, a poveča strošek žetonov na zagon. Glejte [Možnosti konteksta](#context-options), [Pravila skupnosti](#community-guidelines) in [Obseg: filtri URL in jezikovnih oznak](#scope-url-locale).

### Sprožilci

Izberite vsaj en dogodek s seznama. Za sprožilce na podlagi praga glasov in praga prijav morate nastaviti tudi prag. Neobvezno polje **Delay before running** odloži izvedbo po sprožitvi dogodka (uporabno pri pragovih prijav, kjer se glasovi še izravnavajo). Glejte [Pregled dogodkov sprožilcev](#triggers-overview) in [Odloženi sprožilci](#trigger-deferred-delay).

### Dovoljeni klici orodij

Potrdite **Allow any tool calls**, da omogočite celoten nabor orodij. Sicer potrdite posamezna orodja, ki jih agent sme uporabljati - nedovoljena orodja so odstranjena iz nabora modela in ob odpošiljanju zavrnjena. Podrazdelek **Ban options** zaščiti destruktivne različice prepovedi (brisanje vseh komentarjev, prepoved po IP) za eksplicitno privolitev. Glejte [Pregled dovoljenih klicev orodij](#tools-overview) in [Orodje: ban_user](#tool-ban-user).

### Potrditve

Potrdite dejanja, ki jih mora pred izvedbo agenta odobriti človek. Potrditve veljajo samo za orodja, ki jih agent sme priklicati; nedovoljena orodja so zavrnjena v celoti. V regiji EU je **ban_user** zaklenjen v vklopljenem stanju zaradi člena 17 Akta o digitalnih storitvah. Glejte [Potek dela odobritev](#approval-workflow) in [Skladnost z EU DSA člen 17](#eu-dsa-compliance).

### Obvestila o odobritvah

Če so odobritve omogočene, izberite, komu bodo poslana e-poštna obvestila:

- **Vsi skrbniki in moderatorji** - lastniki računov, super skrbniki in skrbniški moderatorji komentarjev.
- **Določeni uporabniki** - ročno izbrani iz dvojnega izbirnika seznamov.

Posamezna pogostost dostave vsakega ocenjevalca (takojšnja, dnevni povzetek po urah, dnevni povzetek) je nastavljena v njegovem lastnem profilu. Glejte [Obvestila o odobritvah](#approval-notifications).

### Statistika

Samo za branje. Skupno število zagonov, časovni žig zadnjega zagona in ID najnovejšega komentarja, ki ga je agent napisal (če obstaja).

### Shranjevanje

Kliknite **Save agent**. Stran se preusmeri nazaj na seznam agentov. Novi agenti so takoj upravičeni do prejemanja sprožilcev v načinu dry-run.

### Poznejše urejanje

Vsaka vrstica na strani seznama agentov ponuja dejanja za posameznega agenta: **Edit**, **Clone**, **Runs**, **Replays**, **Test run**, **Analytics**, **Approvals** in **Delete**. Urejanje agenta ne vpliva retroaktivno na že zabeležene zagoni - zgodovina je ohranjena. Posnetki ponovitve prav tako zamrznejo konfiguracijo agenta v trenutku začetka ponovitve, tako da ostanejo rezultati shranjene ponovitve reproducirljivi tudi po urejanju poziva.
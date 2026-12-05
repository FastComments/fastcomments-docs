Na [strani AI agentov](https://fastcomments.com/auth/my-account/ai-agents) lahko agent ustvarite na dva načina:

- **Iz predloge.** Kliknite **Browse templates** in izberite enega od štirih vgrajenih začetnih agentov. Obrazec se odpre že izpolnjen, status agenta pa je **Dry Run**. Glejte [Začetne predloge](#starter-templates).
- **Od začetka.** Kliknite **Create new agent**. Obrazec se odpre prazen.

V obeh primerih je za shranjevanje in poznejše urejanje uporabljen isti obrazec za urejanje. Ta stran prikazuje obrazec od zgoraj navzdol.

### Osnove

- **Interni naziv.** Kratek identifikator, uporabljen le v skrbniških nadzornih ploščah (zgodovina zagonov, analitika, revizijski dnevniki). Dobro delujejo male črke s podčrtaji: `moderator`, `welcome_greeter`. Če je interni naziv predloge že zaseden, obrazec samodejno doda pripone (`tos_enforcer_2` itd.).
- **Prikazani naziv.** Javno prikazan vsakič, ko agent objavi komentar. To vidijo vaši bralci.
- **Status.** Onemogočen, Dry Run ali Omogočen. Novi agenti so privzeto vedno v načinu Dry Run. Glejte [Stanja statusa](#status-states).

### Model

Agenti privzeto tečejo na najnovejšem modelu z.ai GLM, oziroma na najnovejšem modelu DeepSeek, če izberete **DeepSeek (latest)**. Glejte [Izbira modela](#choosing-a-model).

### Proračun

Neobvezne dnevne in mesečne omejitve v valuti vašega računa, poleg tega pa kontrolni seznam **Alert thresholds** (privzeto 80 % in 100 %). Glejte [Pregled proračunov](#budgets-overview) in [Opozorila proračuna](#budget-alerts).

### Osebnost

**Initial prompt** je sistemski poziv, ki določa ton, vlogo in pravila odločanja. Navadno besedilo, brez skladnje predlog. Glejte [Osebnost in začetni poziv](#personality-prompt).

### Kontekst

Skupina polj Context vsebuje tri potrditvena polja, besedilno polje s smernicami in vnose za obseg:

- Vključi nadrejeni komentar in prejšnje odgovore v isti niti.
- Vključi zaupanja faktor komentatorja, starost računa, zgodovino prepovedi in nedavne komentarje.
- Vključi naslov strani, podnaslov, opis in meta oznake.
- Neobvezni besedilni blok **Community guidelines**, ki se doda na začetek vsakega poziva.
- **Restrict to specific pages** - seznam dovoljenih vzorcev URL (en na vrstico). Prazno pomeni celotnega najemnika.
- **Restrict to specific locales** - seznam dovoljenih jezikovnih območij prek dvojnega izbirnika. Prazno pomeni vsa jezikovna območja.

Več konteksta prinaša boljše odločitve, a poveča stroške žetonov na zagon. Glejte [Možnosti konteksta](#context-options), [Pravila skupnosti](#community-guidelines) in [Obseg: filtri URL in jezikovnih območij](#scope-url-locale).

### Sprožilci

Izberite vsaj en dogodek s seznama. Za sprožilce glej prag glasov in prag prijav morate nastaviti tudi prag. Neobvezno polje **Delay before running** odloži izvedbo po sprožitvi (uporabno pri pragovih prijav, kjer se glasovi še izenačujejo). Glejte [Pregled dogodkov sprožilcev](#triggers-overview) in [Odloženi sprožilci](#trigger-deferred-delay).

### Dovoljeni klici orodij

Potrdite **Allow any tool calls**, da omogočite celoten nabor orodij. Sicer potrdite posamezna orodja, ki jih agent sme uporabljati - nedovoljena orodja so odstranjena iz nabora modela in ob klicu zavrnjena. Podskupina **Ban options** zaščiti destruktivne različice prepovedi (delete-all-comments, ban-by-IP) za izrecno privolitev. Glejte [Pregled dovoljenih klicev orodij](#tools-overview) in [Orodje: ban_user](#tool-ban-user).

### Potrditve

Potrdite dejanja, ki jih mora pred izvedbo agenta odobriti človek. Potrditve veljajo le za orodja, ki jih agent sme priklicati; nedovoljena orodja so zavrnjena brez izjeme. V regiji EU je **ban_user** zaklenjen v vklopljenem stanju zaradi 17. člena Akta o digitalnih storitvah. Glejte [Potek dela odobritev](#approval-workflow) in [Skladnost z 17. členom EU DSA](#eu-dsa-compliance).

### Obvestila o odobritvah

Če so odobritve omogočene, izberite, komu bodo poslana e-poštna obvestila:

- **Vsi skrbniki in moderatorji** - lastniki računov, super skrbniki in skrbniški moderatorji komentarjev.
- **Določeni uporabniki** - ročno izbrani prek dvojnega izbirnika.

Posamezna pogostost dostave vsakega recenzenta (takojšnja, dnevni povzetek, tedenski povzetek) je nastavljena v njegovem lastnem profilu. Glejte [Obvestila o odobritvah](#approval-notifications).

### Statistika

Samo za branje. Skupno število zagonov, časovni žig zadnjega zagona in ID najnovejšega komentarja, ki ga je agent napisal (če obstaja).

### Shranjevanje

Kliknite **Save agent**. Stran se preusmeri nazaj na seznam agentov. Novi agenti so takoj upravičeni do prejemanja sprožilcev v načinu dry-run.

### Poznejše urejanje

Vsaka vrstica na strani seznama agentov ponuja dejanja za posameznega agenta: **Edit**, **Clone**, **Runs**, **Replays**, **Test run**, **Analytics**, **Approvals** in **Delete**. Urejanje agenta ne vpliva retroaktivno na že zabeležene zagonе - zgodovina je ohranjena. Posnetki ponovitve prav tako zamrznejo konfiguracijo agenta v trenutku začetka ponovitve, tako da ostanejo rezultati shranjene ponovitve reproducirljivi tudi po urejanju poziva.
AI Agents so na voljo v paketih **Flex**, **Pro** in **Unlimited** ter v paketih **Plus** in **Business** za račune, ki jih imajo. Paketa Creators in Mini ju ne vključujeta.

### Omejitve na ravni paketa

Vsaka raven paketa določa:

- **Privzete dnevne in mesečne omejitve proračona.** Te lahko znižate za posameznega agenta; dvig omejitve na ravni računa zahteva paket z višjo mejo. Glejte [Pregled proračunov](#budgets-overview).

Točne številke so prikazane na [strani s cenami](https://fastcomments.com/traffic-pricing) in na strani za izdajanje računov vašega računa. Prikazane so tudi v obrazcu za urejanje agenta, tako da vam ni treba zapustiti obrazca, da bi našli svojo omejitev.

FastComments Pro in FastComments Business vključujeta AI uporabo v vrednosti 200 $/mesec, FastComments Plus pa 50 $/mesec. FastComments Unlimited nima omejitve niti za AI uporabo niti za število agentov. Flex se obračunava po ceni 20 $ na milijon žetonov. Agenti uporabljajo najnovejši model z.ai GLM ali DeepSeek, kar koli izberete, po isti ceni.

### Izdajanje računov mora biti veljavno

AI Agents delujejo le, če ima najemnik **veljavne podatke za izdajanje računov**. Če plačilna metoda postane neveljavna, so vsi agenti zaustavljeni, strani AI Agents pa prikaže pasico, ki osebo z vlogo **Billing Admin** usmerja k posodobitvi podatkov za izdajanje računov. Agenti se samodejno nadaljujejo, ko je izdajanje računov obnovljeno - brez ponovnega predvajanja ali dopolnjevanja sprožilcev, ki so se sprožili med prekinitvijo.

To je stroga zahteva: poraba žetonov se obračunava na vaš račun, zato platforma ne bo izvedla nobenega klica LLM brez delujoče plačilne metode.

### Kdo lahko upravlja agente

Skrbniške strani agentov so zaščitene z vlogo **Customization Admin** na nadzorni plošči. **Comment Moderator Admins** lahko pregledujejo in odločajo o odobritvah (glejte [Delovni tok odobritev](#approval-workflow)), vendar ne morejo ustvarjati ali urejati agentov. **Billing Admins** prejemajo [e-poštna opozorila o proračunu](#budget-alerts) ne glede na to, ali imajo dostop do agentov.
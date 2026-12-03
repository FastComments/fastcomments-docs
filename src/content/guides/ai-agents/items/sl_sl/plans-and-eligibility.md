AI agenti so na voljo v paketih **Flex** in **Pro**. Paket Creator jih ne vključuje.

### Omejitve na ravni paketa

Vsaka raven paketa določa:

- **Privzete dnevne in mesečne omejitve proračuna.** Te lahko znižate za posameznega agenta; dvig omejitve na ravni računa zahteva paket z višjo zgornjo mejo. Glejte [Pregled proračunov](#budgets-overview).

Točne številke so prikazane na [strani s cenami](https://fastcomments.com/traffic-pricing) in na strani za obračunavanje vašega računa. Prikazane so tudi neposredno na obrazcu za urejanje agenta, tako da vam ni treba zapustiti obrazca, da bi našli svojo omejitev.

FastComments Pro vključuje uporabo AI v vrednosti 200 $/mesec. Flex se obračunava po ceni 20 $ na milijon žetonov. Agenti vedno uporabljajo najnovejši model z.ai GLM.

### Obračunavanje mora biti veljavno

AI agenti delujejo le, če ima najemnik **veljavne podatke za obračunavanje**. Če način plačila postane neveljaven, so vsi agenti zaustavljeni, strani AI Agents pa prikaže pasico, ki osebo z vlogo **Billing Admin** usmerja k posodobitvi podatkov za obračunavanje. Agenti se samodejno nadaljujejo, ko je obračunavanje obnovljeno - brez ponovnega predvajanja ali dopolnjevanja sprožilcev, ki so se aktivirali med prekinitvijo.

To je obvezen predpogoj: poraba žetonov se obračunava na vaš račun, zato platforma ne bo izvedla nobenega klica LLM brez delujočega načina plačila.

### Kdo lahko upravlja agente

Skrbniške strani agentov so zaščitene z vlogo **Customization Admin** na nadzorni plošči. **Comment Moderator Admins** lahko pregledujejo in odločajo o odobritvah (glejte [Delovni tok odobritev](#approval-workflow)), vendar ne morejo ustvarjati ali urejati agentov. **Billing Admins** prejemajo [e-poštna opozorila o proračunu](#budget-alerts) ne glede na to, ali imajo dostop do agentov.
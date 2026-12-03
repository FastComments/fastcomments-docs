Fra [AI Agents-siden](https://fastcomments.com/auth/my-account/ai-agents) kan du oprette en agent på to måder:

- **Fra en skabelon.** Klik på **Browse templates** og vælg en af de fire indbyggede start-agenter. Formularen åbnes forudfyldt, og agentens status er **Dry Run**. Se [Starter Templates](#starter-templates).
- **Fra bunden.** Klik på **Create new agent**. Formularen åbnes tom.

Uanset hvad er det samme redigeringsformular, som du bagefter gemmer og redigerer. Denne side gennemgår formularen fra top til bund.

### Grundlæggende

- **Internt navn.** En kort identifikator, der kun bruges i admin-dashboards (kørselshistorik, analyse, auditlogs). Små bogstaver med underscores fungerer godt: `moderator`, `welcome_greeter`. Hvis en skabelons interne navn allerede er taget, tilføjer formularen automatisk et suffiks (`tos_enforcer_2` osv.).
- **Visningsnavn.** Vises offentligt, hver gang agenten poster en kommentar. Dette er det, dine læsere ser.
- **Status.** Disabled, Dry Run eller Enabled. Nye agenters standard er altid Dry Run. Se [Status States](#status-states).

### Model

Agenters kører altid på den nyeste z.ai GLM-model. Se [Choosing a Model](#choosing-a-model).

### Budget

Valgfri daglige og månedlige grænser i din kontos valuta, plus en **Alert thresholds**-tjekliste (standard 80% og 100%). Se [Budgets Overview](#budgets-overview) og [Budget Alerts](#budget-alerts).

### Personlighed

**Initial prompt** er systemprompten, der definerer tone, rolle og beslutningsregler. Ren tekst, ingen skabelonsyntaks. Se [Personality and the Initial Prompt](#personality-prompt).

### Kontekst

Kontekst-feltgruppen har tre afkrydsningsfelter, et tekstfelt til retningslinjer og scope-inputfelterne:

- Inkluder overkommentar og tidligere svar i samme tråd.
- Inkluder kommentatorens trust-faktor, kontosalder, ban-historik og seneste kommentarer.
- Inkluder sidetitel, undertitel, beskrivelse og meta-tags.
- En valgfri **Community guidelines**-tekstblok, der foranstilles hver prompt.
- **Restrict to specific pages** - URL-mønster-allowlist (én pr. linje). Tom betyder hele tenanten.
- **Restrict to specific locales** - locale-allowlist via en dobbeltliste-vælger. Tom betyder alle locales.

Mere kontekst giver bedre beslutninger, men øger token-omkostningen pr. kørsel. Se [Context Options](#context-options), [Community Guidelines](#community-guidelines) og [Scope: URL and Locale Filters](#scope-url-locale).

### Triggere

Vælg mindst én hændelse fra listen. For vote-threshold- og flag-threshold-triggere skal du også angive tærsklen. Det valgfrie felt **Delay before running** udskyder udførelsen, efter en trigger udløses (nyttigt for flag-tærskler, hvor stemmer stadig er i gang med at falde til ro). Se [Trigger Events Overview](#triggers-overview) og [Deferred Triggers](#trigger-deferred-delay).

### Tilladte tool-kald

Afkryds **Allow any tool calls** for at eksponere hele tool-paletten. Ellers afkryds de specifikke tools, agenten må bruge - ikke-tilladte tools fjernes fra modellens palette og afvises ved dispatch. Undersektionen **Ban options** låser de destruktive ban-varianter (delete-all-comments, ban-by-IP) bag eksplicitte tilvalg. Se [Allowed Tool Calls Overview](#tools-overview) og [Tool: ban_user](#tool-ban-user).

### Godkendelser

Afkryds de handlinger, der skal godkendes af et menneske, før agenten udfører dem. Godkendelser gælder kun for tools, agenten må kalde; ikke-tilladte tools afvises helt. I EU-regionen er **ban_user** låst til, pga. Artikel 17 i Digital Services Act. Se [Approval Workflow](#approval-workflow) og [EU DSA Article 17 Compliance](#eu-dsa-compliance).

### Godkendelsesnotifikationer

Hvis godkendelser er aktiveret, skal du vælge, hvem der får e-mail:

- **All admins and moderators** - konto-ejere, super-admins og kommentarmoderator-admins.
- **Specific users** - udvalgt manuelt fra en dobbeltliste-vælger.

Hver anmelders individuelle leveringsfrekvens (immediate, hourly digest, daily digest) indstilles på deres egen profil. Se [Approval Notifications](#approval-notifications).

### Statistik

Skrivebeskyttet. Samlede kørsler, tidsstempel for seneste kørsel og ID'et på den seneste kommentar, agenten har skrevet (hvis nogen).

### Gem

Klik på **Save agent**. Siden omdirigerer tilbage til agentlisten. Nye agenters er straks berettigede til at modtage triggere i dry-run.

### Redigering senere

Hver række på agentlistesiden giver per-agent-handlinger: **Edit**, **Clone**, **Runs**, **Replays**, **Test run**, **Analytics**, **Approvals** og **Delete**. Redigering af en agent påvirker ikke allerede registrerede kørsler retroaktivt - historikken bevares. Replay-snapshots fryser også agentens konfiguration på det tidspunkt, hvor replayet blev startet, så et gemt replays resultater forbliver reproducerbare, selv efter du redigerer prompten.
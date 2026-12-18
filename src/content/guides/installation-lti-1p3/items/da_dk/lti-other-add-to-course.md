Når FastComments er registreret på platformen, tilføjer undervisere det til kursusindhold via platformens standardflows for eksterne værktøjer. Denne side dækker Sakai 23.x og Schoology Enterprise.

#### Lås offentlig adgang (anbefales)

Som standard er FastComments kommentardata offentligt læsbare på begge platforme. Alle, der kan gætte en tråds URL eller API-endpoint, kan se dens kommentarer, selv uden for Sakai eller Schoology. For kursusdiskussioner vil du næsten helt sikkert begrænse visningen til kun tilmeldte studerende.

Åbn din <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">side til widgettilpasning</a> og opret en regel med **Require SSO To View Comments** aktiveret, og sæt derefter sikkerhedsniveauet til **Secure SSO**, så tråde kun kan indlæses via den signerede LTI-launch.

Se [Beskyttelse af kommentartråde med Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments) for den fulde gennemgang, inklusive hvordan man afgrænser reglen til et enkelt domæne eller en enkelt side.

#### Sakai

**1. Tilføj FastComments til et site**

Site-administratoren aktiverer værktøjet pr. site:

1. Åbn sitet og klik på **Site Info** i venstre navigation.
2. Klik på **Manage Tools**.
3. Rul til listen **External Tools** og slå **FastComments** til.
4. Klik på **Continue**, gennemgå værktøjslisten, og klik derefter på **Finish**.

FastComments vises nu som et menupunkt i venstre navigation på sitet.

**2. Omarranger menupunktet i venstre navigation**

Gå til **Site Info** > **Tool Order**. Træk **FastComments** til den ønskede position og klik på **Save**. Du kan også omdøbe navnelabelen og skjule den for studerende fra denne skærm.

**3. Indlejring inline på en Lessons-side**

For at placere FastComments direkte inde på en Lessons-side i stedet for som et selvstændigt værktøj i venstre navigation:

1. Åbn **Lessons**-værktøjet på sitet.
2. Klik på **Add Content** > **Add External Tool**.
3. Vælg **FastComments** fra listen.
4. Hvis FastComments annoncerede Deep Linking under registreringen, åbner Sakai FastComments' stilvælger til kommentering: behold **Comments**, eller vælg **Collab Chat** (eller **Collab Chat + Comments**) og indsæt en tekst, og klik derefter på **Add**. Hvis Deep Linking ikke blev annonceret, indsætter Sakai et standardlaunch-link med kommentarer.
5. Gem Lessons-elementet.

Hver indlejret instans får sin egen tråd, afgrænset til det pågældende resource link.

**4. Tilladelsesjusteringer for studerende adgang**

Sakai styrer eksterne værktøjs-launches via Realms. For at bekræfte, at studerende kan starte FastComments:

1. Log ind som Sakai-administrator og åbn **Administration Workspace** > **Realms**.
2. Åbn det relevante realm (f.eks. `!site.template.course` eller det specifikke site-realm).
3. Bekræft, at `access`-rollen har `lti.launch` aktiveret, og at rolletilladelserne i gruppen **external.tools** er givet.
4. Gem realm'et.

For overrides på site-niveau kan administratoren justere værktøjets synlighed pr. rolle fra **Site Info** > **Tool Order** ved at skjule eller vise FastComments pr. rolle.

**5. Hvad de studerende ser**

De studerende klikker på FastComments-menupunktet i venstre navigation (eller ruller til det indlejrede Lessons-blok) og lander direkte i den trådede kommentarvisning. SSO er automatisk: Sakai sender brugerens identitet i LTI-launchen, og FastComments logger dem ind under deres Sakai-konto.

Rolletilknytning:

- Sakai `Instructor` -> FastComments-moderator
- Sakai `Admin` (admin i Administration Workspace) -> FastComments-administrator
- Sakai `Student` / `access` -> FastComments-kommentator

**6. Sakai-fælder**

- **Værktøjet er ikke synligt i Manage Tools.** Hvis FastComments ikke vises i External Tools-listen, skal Sakai-administratoren åbne værktøjsregistret (**Administration Workspace** > **External Tools** > **FastComments**) og sætte **Stealthed** til `false`. Stealthed-værktøjer er skjult i den pr. site-baserede Manage Tools-vælger.
- **Launches fejler i browsere med delt session.** Sakais portal-CSRF-token er bundet til browsersessionen. Hvis en studerende er logget ind på to Sakai-sites i forskellige faner eller har en forældet session, returnerer launchen en 403. Løsning: luk andre Sakai-faner, log ud, log ind igen og start igen. Administratorer kan også hæve `sakai.csrf.token.cache.ttl`, hvis det sker på tværs af klyngen.
- **Frame-indlejring.** Bekræft, at `lti.frameheight` i `sakai.properties` er stor nok (600 eller højere), så kommentartråden ikke bliver klippet af inde på en Lessons-side.

#### Schoology

Schoology Enterprise har to installationsscenarier. Bekræft, hvilket der gælder, før værktøjet tilføjes til et kursus.

**1. To installationsscenarier**

- **(a) Enterprise-niveau installation.** Schoology-systemadministratoren installerede FastComments på organisationsniveau og tildelte det til alle kurser eller til specifikke kursusskabeloner. Undervisere springer installationen over og går direkte til "Add Materials".
- **(b) Underviserens egen installation.** Underviseren installerer værktøjet i et enkelt kursus fra **Course Options** > **External Tools** > **Install LTI Apps**. Selvinstallation kræver, at systemadministratoren først har godkendt FastComments-appen på organisationsniveau.

**2. Tilføj FastComments som kursusmateriale**

Inde i kurset:

1. Åbn kurset og gå til **Materials**.
2. Klik på **Add Materials** > **Add File/Link/External Tool**.
3. Vælg **External Tool**.
4. Vælg **FastComments** fra listen over registrerede værktøjer.
5. Angiv et **Name** (det er dette, de studerende ser i materialelisten) og en valgfri **Description**.
6. Lad **Enable Grading** (karakteroverførsel) være **OFF**. FastComments rapporterer ikke karakterer tilbage til Schoology, så aktivering af karakteroverførsel opretter en tom kolonne i karakterbogen.
7. Klik på **Submit**.

Materialet vises nu i kursusmateriaelisten og åbner FastComments-tråden, når der klikkes på det.

**3. Inline-indlejring via Rich Text-editoren**

Hvis systemadministratoren aktiverede Deep Linking-placering for FastComments under registreringen, kan undervisere indlejre kommentartråden i ethvert Rich Text-felt (opgaveinstruktioner, sideindhold, diskussionsprompter):

1. Åbn Rich Text-editoren på den pågældende side.
2. Klik på **External Tool**-ikonet (puslespilsbrikken) i værktøjslinjen.
3. Vælg **FastComments**.
4. I FastComments' stilvælger til kommentering: behold **Comments**, eller vælg en Collab Chat-stil og indsæt en tekst, og klik derefter på **Add**. Se [Kommenteringsstile](#lti-commenting-styles).
5. Gem siden.

Hvis External Tool-knappen ikke vises i Rich Text-editoren, er Deep Linking deaktiveret for dette værktøj på denne tenant. Se fælderne nedenfor.

**4. Synlighed og sektionstildelinger**

Schoology afgrænser værktøjets tilgængelighed pr. sektion via Course Options:

1. Fra kurset klikker du på **Course Options** > **External Tools**.
2. For hver installeret LTI-app styrer du, om den er tilgængelig for alle sektioner i kurset eller kun for specifikke sektioner.
3. For at begrænse FastComments til bestemte sektioner fjerner du afkrydsningen for de sektioner, der ikke skal se værktøjet.
4. Adgang på sektionsniveau styrer også, hvilke sektioner der ser **Add Materials** > **External Tool**-punktet for FastComments.

**5. Hvad de studerende ser**

De studerende klikker på FastComments-materialet (eller ruller til den inline-indlejrede visning) og lander i den trådede diskussion. SSO er automatisk via Schoology LTI-launchen under deres Schoology-konto.

Rolletilknytning:

- Schoology `Administrator` -> FastComments-administrator
- Schoology `Instructor` -> FastComments-moderator
- Schoology `Student` -> FastComments-kommentator

**6. Schoology-fælder**

- **Kun Enterprise.** Personlige og gratis Schoology-konti kan ikke installere LTI 1.3-værktøjer. Hvis din tenant er på den gratis version, mangler **External Tools**-muligheden i Course Options. Opgrader til Schoology Enterprise for at bruge FastComments.
- **Deep Linking deaktiveret som tenant-standard.** Nogle Schoology-tenants begrænser Deep Linking-placering på organisationsniveau. I så fald ser underviserne kun **Add Materials** > **External Tool**-flowet og ikke External Tool-knappen i Rich Text-editoren. For at aktivere inline-indlejring går systemadministratoren til **System Settings** > **Integration** > **LTI 1.3** > **FastComments** og aktiverer **Content Item / Deep Linking**-placeringen og gemmer derefter.
- **Override af tildeling pr. sektion.** Hvis FastComments er tildelt på enterprise-niveau, men underviseren ikke kan se det i **Add Materials**, er kursets sektion udeladt af tildelingen på organisationsniveau. Bed systemadministratoren om at tilføje sektionen til FastComments-app-tildelingen.
- **Materiale-navn vs. trådidentitet.** Omdøbning af materialet i Schoology flytter ikke kommentartråden. Tråde nøgles på LTI resource link-ID'et, så en omdøbning bevarer samme tråd; sletning og genskabelse af materialet opretter en ny, tom tråd.
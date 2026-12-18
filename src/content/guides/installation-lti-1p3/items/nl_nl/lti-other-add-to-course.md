Zodra FastComments op het platform is geregistreerd, voegen docenten het toe aan cursusmateriaal via de standaard externe tool-flows van het platform. Deze pagina behandelt Sakai 23.x en Schoology Enterprise.

#### Openbare Toegang Blokkeren (Aanbevolen)

Standaard zijn FastComments-commentaargegevens op beide platforms publiek leesbaar. Iedereen die de URL van een thread of een API-endpoint kan raden, kan de reacties bekijken, zelfs buiten Sakai of Schoology. Voor cursusdiscussies wil je het bekijken vrijwel zeker beperken tot alleen ingeschreven studenten.

Open je <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">widget-aanpassingspagina</a> en maak een regel aan met **Require SSO To View Comments** ingeschakeld, en stel vervolgens het beveiligingsniveau in op **Secure SSO**, zodat threads alleen via de ondertekende LTI-launch kunnen worden geladen.

Zie [Commentaarthreads Beveiligen Met Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments) voor de volledige uitleg, inclusief hoe je de regel beperkt tot één domein of pagina.

#### Sakai

**1. FastComments toevoegen aan een site**

De sitebeheerder schakelt de tool per site in:

1. Open de site en klik op **Site Info** in de linkernavigatie.
2. Klik op **Manage Tools**.
3. Scroll naar de lijst **External Tools** en zet **FastComments** aan.
4. Klik op **Continue**, controleer de toollijst en klik op **Finish**.

FastComments verschijnt nu als een item in de linkernavigatie van de site.

**2. Het item in de linkernavigatie herordenen**

Ga naar **Site Info** > **Tool Order**. Sleep **FastComments** naar de gewenste positie en klik op **Save**. Je kunt op dit scherm ook het navigatielabel hernoemen en het verbergen voor studenten.

**3. Inline insluiten op een Lessons-pagina**

Om FastComments direct binnen een Lessons-pagina te plaatsen in plaats van als een zelfstandige tool in de linkernavigatie:

1. Open de tool **Lessons** in de site.
2. Klik op **Add Content** > **Add External Tool**.
3. Selecteer **FastComments** uit de lijst.
4. Als FastComments Deep Linking heeft aangekondigd tijdens de registratie, opent Sakai de FastComments-commentaarstijlkiezer: houd **Comments** aan, of kies **Collab Chat** (of **Collab Chat + Comments**) en plak een leestekst, en klik op **Add**. Als Deep Linking niet is aangekondigd, voegt Sakai een standaard launch-link met reacties in.
5. Sla het Lessons-item op.

Elke ingesloten instantie krijgt zijn eigen thread, afgebakend tot die resourcelink.

**4. Permissie-aanpassingen voor studententoegang**

Sakai regelt externe tool-launches via Realms. Om te bevestigen dat studenten FastComments kunnen starten:

1. Log in als Sakai-beheerder en open **Administration Workspace** > **Realms**.
2. Open de betreffende realm (bijvoorbeeld `!site.template.course` of de specifieke site-realm).
3. Controleer of de rol `access` `lti.launch` heeft ingeschakeld en of de rolmachtigingen in de groep **external.tools** zijn verleend.
4. Sla de realm op.

Voor overschrijdingen op siteniveau kan de beheerder de toolzichtbaarheid per rol aanpassen via **Site Info** > **Tool Order** door FastComments per rol te verbergen of te tonen.

**5. Wat studenten zien**

Studenten klikken op het FastComments-item in de linkernavigatie (of scrollen naar het ingesloten Lessons-blok) en komen direct in de threadweergave met reacties. SSO verloopt automatisch: Sakai stuurt de identiteit van de gebruiker mee in de LTI-launch en FastComments logt hem/haar in onder zijn/haar Sakai-account.

Roltoewijzing:

- Sakai `Instructor` -> FastComments-moderator
- Sakai `Admin` (beheerder in Administration Workspace) -> FastComments-beheerder
- Sakai `Student` / `access` -> FastComments-reactiegever

**6. Valkuilen in Sakai**

- **Tool niet zichtbaar in Manage Tools.** Als FastComments niet verschijnt in de lijst External Tools, moet de Sakai-beheerder het toolregister openen (**Administration Workspace** > **External Tools** > **FastComments**) en **Stealthed** op `false` zetten. Stealthed tools zijn verborgen in de per-site Manage Tools-kiezer.
- **Launches die breken in browsers met gedeelde sessies.** Het CSRF-token van de Sakai-portal is gekoppeld aan de browsersessie. Als een student in twee Sakai-sites is ingelogd in verschillende tabbladen of een verouderde sessie heeft, geeft de launch een 403 terug. Oplossing: sluit andere Sakai-tabbladen, log uit, log weer in en start opnieuw. Beheerders kunnen ook `sakai.csrf.token.cache.ttl` verhogen als dit clusterbreed voorkomt.
- **Insluiten in frames.** Controleer of `lti.frameheight` in `sakai.properties` groot genoeg is (600 of hoger), zodat de commentaarthread niet wordt afgesneden binnen een Lessons-pagina.

#### Schoology

Schoology Enterprise kent twee installatiescenario's. Bepaal welke van toepassing is voordat je de tool aan een cursus toevoegt.

**1. Twee installatiescenario's**

- **(a) Installatie op Enterprise-niveau.** De Schoology-systeembeheerder heeft FastComments op organisatieniveau geïnstalleerd en toegewezen aan alle cursussen of aan specifieke cursussjablonen. Docenten slaan de installatie over en gaan direct naar "Add Materials".
- **(b) Zelfinstallatie door docent.** De docent installeert de tool in een enkele cursus via **Course Options** > **External Tools** > **Install LTI Apps**. Zelfinstallatie vereist dat de Systeembeheerder de FastComments-app eerst op organisatieniveau heeft goedgekeurd.

**2. FastComments toevoegen als cursusmateriaal**

Binnen de cursus:

1. Open de cursus en ga naar **Materials**.
2. Klik op **Add Materials** > **Add File/Link/External Tool**.
3. Kies **External Tool**.
4. Selecteer **FastComments** uit de lijst met geregistreerde tools.
5. Stel een **Name** in (dit is wat studenten zien in de materialenlijst) en een optionele **Description**.
6. Laat **Enable Grading** (cijferdoorgifte) **UIT**. FastComments rapporteert geen cijfers terug aan Schoology, dus het inschakelen van cijferdoorgifte creëert een lege kolom in het cijferboek.
7. Klik op **Submit**.

Het materiaal verschijnt nu in de cursusmaterialenlijst en opent de FastComments-thread wanneer erop wordt geklikt.

**3. Inline insluiten via de Rich Text-editor**

Als de Systeembeheerder tijdens de registratie de Deep Linking-plaatsing voor FastComments heeft ingeschakeld, kunnen docenten de commentaarthread insluiten in elk Rich Text-veld (opdrachtinstructies, paginainhoud, discussieprompts):

1. Open de Rich Text-editor op de doelpagina.
2. Klik op het **External Tool**-puzzelstuk-icoon in de werkbalk.
3. Kies **FastComments**.
4. Houd in de FastComments-commentaarstijlkiezer **Comments** aan of kies een Collab Chat-stijl en plak een leestekst, en klik op **Add**. Zie [Commentaarstijlen](#lti-commenting-styles).
5. Sla de pagina op.

Als de External Tool-knop niet verschijnt in de Rich Text-editor, is Deep Linking voor deze tool op deze tenant uitgeschakeld. Zie de valkuilen hieronder.

**4. Zichtbaarheid en sectietoewijzingen**

Schoology regelt de beschikbaarheid van tools per sectie via Course Options:

1. Klik vanuit de cursus op **Course Options** > **External Tools**.
2. Voor elke geïnstalleerde LTI-app bepaal je of deze beschikbaar is voor alle secties in de cursus of voor specifieke secties.
3. Om FastComments te beperken tot bepaalde secties, vink je de secties uit die de tool niet moeten zien.
4. Toegang op sectieniveau bepaalt ook welke secties het item **Add Materials** > **External Tool** voor FastComments zien.

**5. Wat studenten zien**

Studenten klikken op het FastComments-materiaal (of scrollen naar de inline-insluiting) en komen in de threadweergave van de discussie. SSO verloopt automatisch via de Schoology LTI-launch onder hun Schoology-account.

Roltoewijzing:

- Schoology `Administrator` -> FastComments-beheerder
- Schoology `Instructor` -> FastComments-moderator
- Schoology `Student` -> FastComments-reactiegever

**6. Valkuilen in Schoology**

- **Alleen Enterprise.** Persoonlijke en gratis Schoology-accounts kunnen geen LTI 1.3-tools installeren. Als je tenant op het gratis niveau zit, ontbreekt de optie **External Tools** in Course Options. Upgrade naar Schoology Enterprise om FastComments te gebruiken.
- **Deep Linking standaard uitgeschakeld per tenant.** Sommige Schoology-tenants beperken Deep Linking-plaatsing op organisatieniveau. In dat geval zien docenten alleen de flow **Add Materials** > **External Tool** en niet de External Tool-knop in de Rich Text-editor. Om inline insluiten in te schakelen, gaat de Systeembeheerder naar **System Settings** > **Integration** > **LTI 1.3** > **FastComments**, schakelt de plaatsing **Content Item / Deep Linking** in en slaat op.
- **Overschrijving van sectietoewijzing.** Als FastComments op Enterprise-niveau is toegewezen maar de docent het niet ziet in **Add Materials**, dan is de sectie van de cursus uitgesloten van de toewijzing op organisatieniveau. Vraag de Systeembeheerder om de sectie toe te voegen aan de FastComments-app-toewijzing.
- **Materiaalnaam vs. thread-identiteit.** Het hernoemen van het materiaal in Schoology verplaatst de commentaarthread niet. Threads zijn gekoppeld aan de LTI resource link ID, dus een hernoeming behoudt dezelfde thread; het verwijderen en opnieuw aanmaken van het materiaal creëert een nieuwe, lege thread.
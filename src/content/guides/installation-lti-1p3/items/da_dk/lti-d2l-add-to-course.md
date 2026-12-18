Denne side dækker tilføjelse af FastComments til et Brightspace-kursus, efter at en administrator har registreret værktøjet og oprettet en deployment. Hvis værktøjet endnu ikke er registreret, se først D2L-registreringsguiden.

<div class="screenshot white-bg">
    <div class="title">FastComments indlejret som et emne i et modul i Brightspace</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-d2l-comments-in-unit.png" alt="FastComments kørende inde i et Brightspace-modul, med trådede kommentarer og en @-mention-vælger" />
</div>

Brightspace leveres med to indholdsredigeringsoplevelser: **Classic Content** og **New Content Experience** (også kaldet **Lessons**). Begge understøtter FastComments, men menustierne adskiller sig. Hvert afsnit nedenfor dækker begge, hvor de afviger.

#### Find FastComments-værktøjet

FastComments-værktøjet vises to steder i en kursusindholdsredigering:

1. Aktivitetsvælgeren, som nås fra et moduls/units **Add Existing**-knap (mærket **Add Existing Activities** i ældre Brightspace-versioner). FastComments vises direkte i vælgeren i aktuelle Brightspace-builds; ældre versioner placerer den under en **External Learning Tools**-undermenu. Begge veje tilføjer FastComments som et selvstændigt emne.
2. **Insert Stuff**-dialogen i HTML-editoren, under **LTI Advantage**. Dette indlejrer FastComments inline i et HTML-emne via LTI deep linking-flowet.

Hvis FastComments ikke vises i nogen af vælgerne, er deploymenten ikke aktiveret for den org-unit, der indeholder kurset. Bed din Brightspace-administrator om at åbne **Admin Tools** > **Manage Extensibility** > **LTI Advantage** > FastComments-værktøjet > **View Deployments**, åbne deploymenten og tilføje kursets org-unit (eller en overordnet org-unit) under **Org Units**.

#### Tilføj FastComments som et emne i et modul

Classic Content:

1. Åbn kurset og klik på **Content** i navbar'en.
2. Vælg det modul, der skal indeholde diskussionen (eller opret et via **Add a module**).
3. Klik på **Add Existing** (ældre Brightspace: **Add Existing Activities** > **External Learning Tools**).
4. I vælgeren skal du klikke på **FastComments**. Brightspace opretter et emne i modulet og returnerer dig til indholdsvisningen.
5. Klik på det nye emne. Omdøb det til noget beskrivende som `FastComments Discussion` via den inline titelredigering.

New Content Experience (Lessons):

1. Åbn kurset og klik på **Content**.
2. Åbn den unit og det lesson, der skal indeholde diskussionen.
3. Klik på **Add** > **Existing Activity** og vælg **FastComments** (ældre Brightspace: indlejret under **External Learning Tools**).
4. Aktiviteten tilføjes til lesson'en.
5. Klik på aktivitetens titel for at omdøbe den.

Første gang en bruger (instruktør eller studerende) åbner emnet, initialiserer FastComments tråden for den pågældende resource link. Tråden er bundet til resource link-ID'et, så omdøbning eller flytning af emnet ændrer ikke, hvilken tråd der indlæses.

#### Indlejring af FastComments inline i et HTML-emne

Brug dette flow, når du ønsker, at kommentarer skal vises under en læsning, en video eller andet indhold på samme emneside i stedet for som et separat emne.

1. Åbn eller opret et HTML-emne i modulet/lesson'en.
2. Klik på **Edit HTML** for at åbne Brightspace HTML-editoren.
3. Placer markøren der, hvor kommentartråden skal vises.
4. Klik på **Insert Stuff**-knappen (puslespils-ikonet i editor-værktøjslinjen).
5. I Insert Stuff-dialogen skal du rulle til **LTI Advantage** og klikke på **FastComments**.
6. FastComments spørger til en kommentarstil. Behold **Comments** for en kommentartråd, eller vælg **Collab Chat** (eller **Collab Chat + Comments**) og indsæt en tekst, som de studerende kan fremhæve og diskutere inline. Klik på **Add**. Se [Commenting Styles](#lti-commenting-styles).
7. Brightspace vender tilbage til HTML-editoren med en pladsholder-blok, der repræsenterer LTI-launchen. Klik på **Save and Close** på emnet.

Når emnet indlæses, erstatter Brightspace pladsholderen med en iframe, der automatisk starter FastComments via LTI. De studerende ser diskussionstråden inline.

Et enkelt HTML-emne kan indeholde flere deep-linked FastComments-indlejringer. Hver indlejring får sin egen tråd, fordi hver deep link producerer et distinkt resource link-ID.

#### Modul-emne vs. inline Quicklink

Vælg **modul-emne**-tilgangen, når:

- Diskussionen er den primære aktivitet for det trin i modulet.
- Du ønsker, at emnet skal vises i Brightspace's indholdsfortegnelse, completion tracking og Class Progress.

Vælg **inline-indlejring**-tilgangen, når:

- Kommentarer skal placeres under andet indhold på samme side.
- Du ikke ønsker et separat completion-sporbart element i indholdsfortegnelsen.

#### Synlighed, udkast og release conditions

Et nyt FastComments-emne er som standard synligt for de studerende. For at skjule det, mens du opsætter det:

1. I indholdsredigeringen skal du klikke på emnets titel (Classic) eller tre-punkts-menuen på aktiviteten (New Content Experience).
2. Sæt status til **Draft** (Classic) eller slå **Visibility** fra (New Content Experience).

Udkast-emner er usynlige for de studerende. Instruktører og TAs ser dem stadig med et "Draft"-mærke.

For at begrænse emnet til en specifik gruppe eller sektion:

1. Åbn emnet.
2. Klik på emnets titelmenu > **Edit Properties In-place** (Classic) eller **Edit** > **Restrictions** (New Content Experience).
3. Under **Release Conditions** skal du klikke på **Create**.
4. Vælg **Group enrollment** eller **Section enrollment**, vælg gruppen/sektionen og gem.

Release conditions stables sammen med FastComments' egen rolletilknytning. Studerende, der ikke kan se emnet, får ikke en LTI-launch.

#### Hvad de studerende ser ved første launch

Når en studerende klikker på emnet (eller indlæser et HTML-emne med en indlejring):

1. Brightspace udfører LTI 1.3-launchen i baggrunden.
2. FastComments modtager den studerendes navn, e-mail, avatar-URL og LMS-rolle og logger dem automatisk ind. Der er intet FastComments-loginprompt.
3. Kommentartråden for den pågældende resource link vises inde i Brightspace-iframe'en.

Rolletilknytning ved launch:

- Brightspace `Administrator` bliver FastComments **admin** for tråden (fuld moderering, sletning, ban og konfigurationsadgang).
- Brightspace `Instructor` bliver FastComments **moderator** (pin, hide, delete, ban).
- Alle andre roller (`Learner`, `TeachingAssistant` osv.) bliver standardkommentatorer.

Kommentarer tilskrives den studerendes Brightspace-konto. Hvis den studerende redigerer deres navn eller avatar i Brightspace, synkroniseres ændringen ved næste LTI-launch.

#### Lås offentlig adgang (anbefalet)

Som standard er FastComments-kommentardata offentligt læsbare. Enhver, der kan gætte en tråds URL eller API-endpoint, kan se dens kommentarer, selv uden for Brightspace. Til kursusdiskussioner vil du næsten helt sikkert begrænse visning til kun tilmeldte studerende.

Åbn din <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">widget-tilpasningsside</a> og opret en regel med **Require SSO To View Comments** aktiveret, og sæt derefter sikkerhedsniveauet til **Secure SSO**, så tråde kun kan indlæses via den signerede LTI-launch.

Se [Protecting Comment Threads With Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments) for den fulde gennemgang, herunder hvordan du afgrænser reglen til et enkelt domæne eller en enkelt side.

#### Iframe-højde og resize

FastComments udsender `org.imsglobal.lti.frameResize` postMessage ved hver trådrendering og ved indholdsændringer (ny kommentar, udvid svar). Brightspace lytter efter denne besked og justerer iframe-højden, så tråden ikke klippes og ikke viser en indre scrollbar.

Hvis iframe'en forbliver på en fast, lav højde:

- Bekræft, at kurset indlæses over HTTPS. Brightspace's postMessage-listener afviser mixed-content-frames.
- Bekræft, at ingen browserudvidelse blokerer postMessage-kanalen.
- For inline-indlejringer i et HTML-emne må den omgivende HTML ikke pakke iframe'en ind i en container med fast højde. Fjern eventuel inline `style="height: ..."` fra det overordnede element.

#### Brightspace-specifikke faldgruber

**Værktøjet vises ikke i Add Existing-vælgeren.** Deploymenten er ikke aktiveret for dette kursus' org-unit. En administrator skal tilføje org-uniten (eller en overordnet) til deploymentens **Org Units**-liste. Værktøjsregistrering alene er ikke nok; deploymenten afgrænser, hvilke kurser der ser værktøjet.

**`deployment_id`-mismatch ved launch.** FastComments TOFU-fastsætter den første `deployment_id`, den ser for en registrering. Hvis en administrator sletter den oprindelige deployment og opretter en ny, afvises launches fra den nye deployment med en deployment mismatch-fejl. Løsningen er at registrere FastComments igen (generér en ny registrerings-URL (<a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">få den her</a>) og kør Dynamic Registration igen); den gamle konfigurationspost erstattes.

**Værktøjet launcher, men viser "Invalid LTI launch".** Kurset er i en anden tenant/org-struktur end deploymenten dækker, eller deploymenten blev deaktiveret efter registrering. Tjek igen **Admin Tools** > **Manage Extensibility** > **LTI Advantage** > FastComments > **Enabled**-kontakten og deploymentens org-unit-liste.

**Navne og roller mangler i FastComments.** Brightspace sender LTI-launches med Names and Role Provisioning Services (NRPS)-claims. Hvis et kursus blev opgraderet fra et ældre LTI 1.1-link, mangler launchen `name`- og `email`-claims. Tilføj FastComments-emnet igen via **Add Existing** (migrér ikke det gamle link), så launchen bruger LTI 1.3.

**Indlejringen viser en loginskærm i stedet for auto-SSO.** HTML-emnet blev indsat som en almindelig `<iframe>`, der peger på FastComments, i stedet for via **Insert Stuff** > **LTI Advantage**. Almindelige iframes springer LTI-launchen over og lander brugerne på den offentlige FastComments-side. Slet iframe'en og indsæt den igen via Insert Stuff-flowet.
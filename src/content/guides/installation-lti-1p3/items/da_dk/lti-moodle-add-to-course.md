Denne guide dækker tilføjelse af FastComments til et Moodle 4.x-kursus, efter at en siteadministrator har registreret værktøjet og sat det til at vises i aktivitetsvælgeren. Hvis FastComments endnu ikke er registreret, så se først Moodle-registreringsguiden.

#### Åbn kurset i redigeringstilstand

1. Log ind på Moodle som Redigerende underviser (eller højere) for kurset.
2. Åbn kurset.
3. Slå **Redigeringstilstand** til med kontakten i øverste højre hjørne af kursushovedet.

Moodle 4.x erstattede den ældre "Tilføj en aktivitet eller ressource"-dropdown, som 3.x brugte, med en fuldskærms-dialog for aktivitetsvælgeren. Moodle 4.5 beholder samme vælger, men tilføjer en række med stjernemarkerede/favoritter øverst, så det at fastgøre FastComments én gang gør det hurtigere at finde i senere sektioner.

#### Tilføj FastComments-aktiviteten

1. Rul ned til den kursussektion (emne eller uge), hvor diskussionen skal ligge.
2. Klik på **Tilføj en aktivitet eller ressource** i bunden af den sektion.
3. I vælgerdialogen skal du vælge **FastComments**. Hvis du ikke kan se den, så spring ned til afsnittet om faldgruber nedenfor.

Formularen med aktivitetsindstillinger åbnes. De felter, der betyder noget:

- **Aktivitetsnavn** (påkrævet). Vises på kurssiden og i karakterbogen. Eksempel: `Week 3 Discussion`.
- **Aktivitetsbeskrivelse**. Valgfri indledende tekst, der vises over kommentartråden.
- **Vis beskrivelse på kurssiden**. Sæt flueben her, hvis du vil have beskrivelsen synlig uden at klikke ind i aktiviteten.
- **Forudkonfigureret værktøj**. Sæt til `FastComments` (vælges automatisk, når det startes fra vælgeren). Skift ikke dette.
- **Startcontainer**. Sæt til **Nyt vindue**. Se afsnittet om faldgruber for, hvorfor "Samme vindue" fejler i nogle Moodle-udrulninger.
- **Værktøjs-URL**, **Offentlig nøgle**, **Delt hemmelighed**, **Brugerdefinerede parametre**. Lad dem stå tomme. Dynamisk registrering håndterede disse på site-niveau.

Rul til bunden og klik på **Gem og vend tilbage til kursus** (eller **Gem og vis** for at åbne aktiviteten med det samme).

Aktiviteten vises som en række i sektionen med FastComments-ikonet. Studerende klikker på rækken for at åbne kommentartråden.

#### Indlejring af FastComments inline med editoren

For en tråd inde i en Side, Bog-kapitel, Lektion eller enhver anden ressource, der bruger Atto- eller TinyMCE-editoren:

1. Åbn ressourcen i redigeringstilstand.
2. Placer markøren der, hvor tråden skal vises.
3. I editorværktøjslinjen skal du klikke på knappen **LTI** / **Eksternt værktøj**. I Atto er den mærket "Indsæt LTI Advantage-indhold". I TinyMCE (standard i Moodle 4.3+) findes den under menuen **Mere** som **Eksterne værktøjer**.
4. Vælg **FastComments** fra værktøjslisten.
5. FastComments spørger til en kommentarstil. Behold **Kommentarer** for en kommentartråd, eller vælg **Collab Chat** (eller **Collab Chat + Kommentarer**) og indsæt en tekst, som de studerende kan fremhæve og diskutere inline. Klik på **Tilføj**. Se [Kommentarstile](#lti-commenting-styles).
6. Editoren indsætter en LTI-pladsholderblok. Gem ressourcen.

Hver indlejret instans er en distinkt tråd, der knyttes til deep-link-indholdselementets ID, så en Side med tre FastComments-indlejringer får tre uafhængige tråde.

#### Begræns adgang og gruppeindstillinger

De standardindstillinger for Moodle-aktiviteter gælder også for FastComments-aktiviteter:

- **Fælles modulindstillinger** > **Gruppetilstand**. At sætte denne til **Adskilte grupper** eller **Synlige grupper** deler ikke FastComments op i tråde pr. gruppe af sig selv. Moodles gruppetilstand filtrerer kun karakterbogen og medlemslisten. For at køre en separat tråd pr. gruppe skal du tilføje én FastComments-aktivitet pr. gruppe og bruge **Begræns adgang** til at afgrænse hver enkelt.
- **Begræns adgang** > **Tilføj begrænsning**. Understøtter standardbetingelserne i Moodle: **Dato**, **Karakter**, **Gruppe**, **Gruppeinddeling**, **Brugerprofil** og indlejrede begrænsningssæt. Brug **Gruppe** til at låse en FastComments-aktivitet til en enkelt gruppe.
- **Aktivitetsfuldførelse**. Sæt til **Studerende skal se denne aktivitet for at fuldføre den**, hvis du vil have fuldførelsessporing. FastComments rapporterer i øjeblikket ikke en fuldførelsesbegivenhed tilbage til Moodle ud over selve opstarten.

#### Rolletilknytning

FastComments læser LTI-`roles`-claim'et, som Moodle sender ved hver opstart, og knytter det som følger:

- Moodle **Manager** eller **Siteadministrator** -> FastComments **admin**
- Moodle **Redigerende underviser** eller **Ikke-redigerende underviser** -> FastComments **moderator**
- Moodle **Studerende** -> FastComments **kommentator**
- Moodle **Gæst** -> skrivebeskyttet

Administratorer kan slette enhver kommentar, udelukke brugere og redigere trådindstillinger. Moderatorer kan slette og godkende kommentarer inde i den tråd, de er startet i. Brugerdefinerede Moodle-roller arver tilknytningen fra den arketype, de blev klonet fra.

#### Hvad de studerende ser

De studerende klikker på FastComments-aktiviteten (eller ruller ned til den indlejrede blok inde i en Side eller Bog). Moodle sender deres identitet til FastComments via LTI-opstarten:

- Intet logind-skærmbillede. FastComments logger dem ind med Moodle-kontoen.
- Deres viste navn, e-mail og avatar kommer fra Moodle.
- Tråden er afgrænset til `(Moodle-site, kursus, ressource-link-ID)`, så den samme aktivitet, der duplikeres til et andet kursus, får en frisk tråd.
- Trådede svar, afstemning og notifikationer fungerer på samme måde som i en selvstændig FastComments-tråd.

#### Lås offentlig adgang (anbefalet)

Som standard er FastComments' kommentardata offentligt læsbare. Enhver, der kan gætte en tråds URL eller API-endpoint, kan se dens kommentarer, selv uden for Moodle. Til kursusdiskussioner vil du næsten helt sikkert begrænse visning til kun tilmeldte studerende.

Åbn din <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">side til widgettilpasning</a> og opret en regel med **Kræv SSO for at se kommentarer** aktiveret, og sæt derefter sikkerhedsniveauet til **Sikker SSO**, så tråde kun kan indlæses gennem den signerede LTI-opstart.

Se [Beskyttelse af kommentartråde med Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments) for den fulde gennemgang, inklusive hvordan du afgrænser reglen til et enkelt domæne eller en enkelt side.

#### Moodle-faldgruber

**FastComments mangler i aktivitetsvælgeren.** Siteadministratoren registrerede værktøjet, men satte ikke **Brug af værktøjskonfiguration** til **Vis i aktivitetsvælger og som forudkonfigureret værktøj**. Rett dette under **Siteadministration** > **Plugins** > **Aktivitetsmoduler** > **Eksternt værktøj** > **Administrer værktøjer** > tandhjulsikonet på FastComments-flisen.

**Opstarten fejler eller viser en tom ramme, når den er sat til "Samme vindue".** Moodles sessioncookies bruger `SameSite=Lax` som standard, og nogle browsere fjerner dem ved det cross-site POST, som LTI 1.3 bruger til at vende tilbage fra FastComments. Sæt **Startcontainer** til **Nyt vindue** på aktiviteten. Dette er et hårdt krav for indlejret FastComments inde i en Side eller Bog, da den editor-indlejrede opstartssti altid åbner et nyt vindue.

**`iss`-claim'et er Moodle-site-URL'en, ikke et tenant-ID.** FastComments bruger Moodle-site-URL'en (værdien af `wwwroot`-konfigurationen) som LTI-issuer. Hvis din Moodle-instans flytter til et nyt domæne, eller du ændrer `wwwroot`, forbliver eksisterende FastComments-tråde knyttet til den gamle issuer og matcher ikke nye opstarter. Registrer værktøjet igen mod den nye URL og migrér om nødvendigt tråde via FastComments-administrationen.

**Sikkerhedskopiering og gendannelse af aktiviteter.** Sikkerhedskopiering af et kursus og gendannelse af det i et nyt kursus skaber nye ressource-link-ID'er, så de gendannede FastComments-aktiviteter starter med tomme tråde. Det oprindelige kursus beholder de oprindelige tråde. Dette er tilsigtet adfærd, ikke en fejl.

**Moodle 4.5 TinyMCE som standard.** Moodle 4.5 leveres med TinyMCE som standardeditor for nye installationer. Knappen til eksternt værktøj findes under menuen **Mere** (`...`) i stedet for i hovedværktøjslinjen. Ældre sites, der er opgraderet fra 4.1, beholder Atto, medmindre en administrator har ændret standarden.
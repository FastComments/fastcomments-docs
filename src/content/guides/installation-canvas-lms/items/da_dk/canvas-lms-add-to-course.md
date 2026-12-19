#### Sådan vises kommentarer i dine kurser

Når LTI-integrationen er aktiveret, og External App er installeret, fungerer FastComments automatisk baseret på de placeringer, du har konfigureret:

#### Opgavevisning

Hvis placeringen **Assignment View** er aktiveret, vises kommentarer automatisk under hver opgave i kurset. Studerende og undervisere ser en trådet kommentarsektion, når de ser en opgave. Der kræves ingen ekstra opsætning pr. opgave.

Hver opgave får sin egen separate kommentartråd.

#### Rich Content Editor-knap

Hvis placeringen **Editor Button** er aktiveret, kan undervisere tilføje FastComments til alt indhold, der bruger Rich Content Editor:

1. Rediger en **Page**, **Quiz** eller **Announcement**.
2. Klik på **FastComments**-knappen i Rich Content Editor-værktøjslinjen.
3. Vælg en kommentarstil: **Comments**, **Collab Chat** eller **Collab Chat + Comments**. For Collab Chat-stilene skal du give læsningen en titel og indsætte dens tekst. Se [Kommentarstile](#canvas-lms-commenting-styles).
4. Klik på **Add**. FastComments indlejres i indholdet.
5. Gem siden.

Når studerende ser siden, indlæses den indlejrede FastComments med en tråd, der er unik for den pågældende side.

**Ser du et FastComments-link i stedet?** Før december 2026 indsatte editor-knappen et link til diskussionen i stedet for at indlejre den. Disse links virker stadig: studerende kan åbne diskussionen fra dem. For at indlejre den på siden skal du tilføje FastComments igen med editor-knappen. Den indlejrede tråd er en ny, så behold det gamle link, hvis det allerede har en diskussion, som studerende stadig skal kunne finde.

#### Moduler

Undervisere kan også tilføje FastComments som et modulelement, hvilket er den sædvanlige måde at tildele en Collab Chat-læsning på:

1. Åbn kursets **Modules**-side.
2. Klik på **+** på et modul for at tilføje et element, og vælg **External Tool**.
3. Klik på **FastComments** på listen.
4. Vælg en kommentarstil, og for Collab Chat skal du give læsningen en titel og indsætte dens tekst. Klik på **Add**.
5. Klik på **Add Item**. Publicer elementet, når du er klar til, at de studerende skal se det.

Canvas viser modulelementets sidetitel fra læsningens titel. De studerende åbner elementet og ser læsningen med Collab Chat knyttet til den.

**Står FastComments ikke under External Tool?** Placeringen for modulelementer blev tilføjet i december 2026. Canvas læser et værktøjs placeringer, når Developer Key gemmes, så nøgler oprettet før da tilbyder kun placeringerne Assignment View og Editor Button. En Canvas-administrator kan tilføje den ved at åbne **Admin > Developer Keys**, redigere FastComments-nøglen og gemme den igen, så Canvas genindlæser konfigurationen fra din Configuration URL. Hvis FastComments blev installeret via Dynamic Registration før da, så <a href="https://fastcomments.com/auth/my-account/help" target="_blank">kontakt os</a>, og vi hjælper dig med at tilføje placeringen. Editor-knappen tilbyder i mellemtiden allerede alle kommentarstile.

#### Automatisk SSO

I alle placeringer logges de studerende automatisk ind via deres Canvas-konto. Navne, e-mails og avatarer synkroniseres via LTI-launch, og der kræves ingen separat login.

#### Lås offentlig adgang (anbefales)

Som standard er FastComments-kommentardata offentligt læsbare. Alle, der kan gætte en tråds URL eller API-endpoint, kan se dens kommentarer, også uden for Canvas. Til kursusdiskussioner vil du næsten helt sikkert begrænse visningen til kun tilmeldte studerende.

Åbn din <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">side til widget-tilpasning</a> og opret en regel med **Require SSO To View Comments** aktiveret, og sæt derefter sikkerhedsniveauet til **Secure SSO**, så tråde kun kan indlæses via den signerede LTI-launch.

Se [Beskyttelse af kommentartråde med Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments) for den fulde gennemgang, herunder hvordan du afgrænser reglen til et enkelt domæne eller en enkelt side.
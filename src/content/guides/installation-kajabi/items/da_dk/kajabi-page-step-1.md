Kajabi webside- og landing pages-sider understøtter en Custom Code-blok. Kajabi kører JavaScript i denne blok, når den er pakket ind i `<script>`-tags, hvilket FastComments-snippet inkluderer.

1. Fra Dashboardet skal du åbne fanen `Website` og åbne siden i sideeditoren. Landing pages er opført under `Website` > `Landing Pages`.
2. Åbn sektionen, hvor kommentarerne skal vises, og klik på `Add block`.
3. Vælg `Custom Code`.
4. Indsæt følgende kode i feltet `Code`.
5. Gem siden.

[code-example-start config = {}; title = 'Kajabi Sidekommentar-kode'; isFunctional = false; code-example-end]

Hver side får sin egen kommentartråd, identificeret ved sidens adresse.

Indsæt ikke snippet i området `Custom Code` under sidens `Settings`-fane. Kajabi accepterer ikke `<script>`-tags i det felt.
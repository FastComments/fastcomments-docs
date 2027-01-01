Elementors HTML-widget accepterer HTML, CSS og JavaScript og er inkluderet i det gratis Elementor-plugin ([HTML widget](https://elementor.com/help/html-widget/)). Brug den til at tilføje kommentarer til en individuel side, f.eks. en landingsside, uden FastComments-pluginet.

Som standard kan kun administratorer bruge HTML-widgeten. Dette kan ændres i Elementors Role Manager.

1. Åbn siden i Elementor-editoren.
2. Træk `HTML`-widgeten fra widgetpanelet til det sted, hvor kommentarerne skal vises.
3. Indsæt følgende kode i feltet `HTML Code`:

[code-example-start config = {}; title = 'FastComments Elementor-kode'; code-example-end]

Udgiv siden, eller opdater den, hvis den allerede er udgivet.

Hvis du er logget ind på FastComments, indeholder kodestykket ovenfor dit tenant-ID. Hvis tenant-ID'et i kodestykket er `demo`, så log ind og genindlæs denne side, eller erstat `demo` med [dit tenant-ID](https://fastcomments.com/auth/my-account/get-acct-code).

#### Kommentartråde

Kodestykket identificerer kommentartråden via sidens URL, så den samme kode kan indsættes på flere sider, og hver side får sin egen tråd. For at bevare tråden, når URL'en ændres, skal du angive et [URL ID](/guide-customizations-and-configuration.html#url-id) i konfigurationen med en forskellig værdi på hver side.

#### Brug kun én metode pr. side

HTML-widgeten fjerner ikke WordPress' kommentarsektion. Hvis siden også viser WordPress' kommentarsektion, så slå `Allow Comments` fra i sideindstillingerne.

Tilføj ikke kodestykket til opslag, der viser kommentarer via FastComments-pluginet. Pluginet identificerer tråde via WordPress-opslagets ID, mens kodestykket bruger sidens URL, så de to ville vise forskellige tråde. Pluginets planlagte synkronisering kopierer ikke kommentarer, der er sendt via kodestykket, til WordPress-databasen.
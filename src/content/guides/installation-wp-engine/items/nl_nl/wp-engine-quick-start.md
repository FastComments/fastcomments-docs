1. Ga in het WordPress-beheer van de WP Engine-omgeving naar `Plugins > Add Plugin`, zoek naar `FastComments` en installeer en activeer vervolgens de plugin.
2. Klik op `FastComments` in het beheermenu en voltooi de installatie.
3. Voeg het domein van de site toe, evenals het `environmentname.wpenginepowered.com`-domein van elke omgeving waarop je test, op de [domeinconfiguratiepagina](https://fastcomments.com/auth/my-account/configure-domains).
4. Maak de paginacache leeg via `WP Engine > Caching > Clear All Caches` in het WordPress-beheer, zodat gecachte pagina's de widget laden.
5. Zet in het WP Engine User Portal `Alternate cron` aan op de `Utilities`-pagina van de omgeving, zodat de commentaarsynchronisatie volgens schema wordt uitgevoerd.
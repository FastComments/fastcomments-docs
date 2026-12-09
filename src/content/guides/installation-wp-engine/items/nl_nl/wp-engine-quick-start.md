1. Ga in de WordPress-beheeromgeving van de WP Engine-omgeving naar `Plugins > Add Plugin`, zoek naar `FastComments`, en installeer en activeer vervolgens de plugin.
2. Klik op `FastComments` in het beheermenu en voltooi de installatie.
3. Voeg het domein van de site toe, evenals het `environmentname.wpenginepowered.com`-domein van elke omgeving waarop je test, op de [domeinconfiguratiepagina](https://fastcomments.com/auth/my-account/configure-domains).
4. Maak de paginacache leeg via `WP Engine > Caching > Clear All Caches` in de WordPress-beheeromgeving, zodat gecachte pagina's de widget laden.
5. Kies hoe reacties worden goedgekeurd en hoe spam wordt afgehandeld op de [Instellingen voor reactiemoderatie](https://fastcomments.com/auth/my-account/moderate-comments/settings)-pagina.
6. Voeg de personen toe die reacties beoordelen op de [Reactiemoderatoren](https://fastcomments.com/auth/my-account/moderate-comments/moderators)-pagina.
7. Zet in het WP Engine User Portal `Alternate cron` aan op de `Utilities`-pagina van de omgeving, zodat de reactiesynchronisatie volgens schema wordt uitgevoerd.
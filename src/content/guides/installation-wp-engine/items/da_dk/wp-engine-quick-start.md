1. I WordPress-administrationspanelet for WP Engine-miljøet, gå til `Plugins > Add Plugin`, søg efter `FastComments`, og installér og aktivér derefter pluginet.
2. Klik på `FastComments` i admin-menuen og gennemfør opsætningen.
3. Tilføj sitets domæne samt `environmentname.wpenginepowered.com`-domænet for ethvert miljø, du tester på, på [domænekonfigurationssiden](https://fastcomments.com/auth/my-account/configure-domains).
4. Ryd sidens cache via `WP Engine > Caching > Clear All Caches` i WordPress-administrationen, så cachelagrede sider indlæser widgetten.
5. I WP Engine User Portal skal du aktivere `Alternate cron` under miljøets `Utilities`-side, så kommentarsynkronisering kører efter planen.
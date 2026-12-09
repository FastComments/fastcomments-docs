1. I WordPress-administrationen for WP Engine-miljøet, gå til `Plugins > Add Plugin`, søg efter `FastComments`, og installér og aktivér derefter pluginet.
2. Klik på `FastComments` i admin-menuen og gennemfør opsætningen.
3. Tilføj sitets domæne samt `environmentname.wpenginepowered.com`-domænet for ethvert miljø, du tester på, på [domænekonfigurationssiden](https://fastcomments.com/auth/my-account/configure-domains).
4. Ryd sidens cache via `WP Engine > Caching > Clear All Caches` i WordPress-administrationen, så cachelagrede sider indlæser widgetten.
5. Vælg, hvordan kommentarer godkendes, og hvordan spam håndteres på siden [Comment Moderation Settings](https://fastcomments.com/auth/my-account/moderate-comments/settings).
6. Tilføj de personer, der gennemgår kommentarer, på siden [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators).
7. I WP Engine User Portal skal du aktivere `Alternate cron` under miljøets `Utilities`-side, så kommentarsynkronisering kører efter planen.
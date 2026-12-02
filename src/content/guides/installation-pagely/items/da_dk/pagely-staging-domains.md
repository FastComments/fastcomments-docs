FastComments-widgeten indlæses kun på domæner, der er angivet på [domænekonfigurationssiden](https://fastcomments.com/auth/my-account/configure-domains) på din konto. Tilføj alle domæner, som siden åbnes på, inklusive produktions-, staging- og preview-hostnames.

#### Preview-URL'er

En app uden et primært domæne serveres på et `*.pressdns.com`-subdomæne i preview-tilstand, og al caching er deaktiveret på preview-URL'er ([Understanding Preview Mode](https://support.pagely.com/hc/en-us/articles/360034968292-Understanding-Preview-Mode)). For at teste FastComments på en preview-URL skal du tilføje det hostname på domænekonfigurationssiden.

#### Staging-sider

En Pagely staging-side er en separat app med sit eget primære domæne, typisk et subdomæne som `staging.example.com` ([Creating a Staging Environment](https://support.pagely.com/hc/en-us/articles/115001622571-Creating-a-Staging-Environment)). Tilføj staging-domænet på domænekonfigurationssiden.

[Pagely Sync](https://support.pagely.com/hc/en-us/articles/203115924-Cloning-WordPress-Sites-with-Pagely-Sync) kopierer både filerne og databasen, så en staging-side klonet fra produktionen bevarer FastComments-pluginets indstillinger. Staging-siden bruger derefter samme FastComments-konto og indlæser de samme kommentartråde som produktionen, fordi pluginet identificerer hver tråd via WordPress-post-ID'et. Kommentarer, der sendes på staging, vises på produktionssiden. Fjern testkommentarer fra FastComments' modereringsside efter test.

Den kopierede database indeholder også tokenet, der forbinder pluginet med FastComments, så staging-siden kører sin egen kommentarsynkronisering med samme konto. Deaktivér pluginet på staging, når det ikke testes. Deaktivering fjerner tokenet fra staging-databasen og stopper synkroniseringen der. Det ændrer ikke produktionssiden.

#### Domænealiasser

Hvis siden svarer på yderligere domæner, der er tilføjet i Atomic under appens `Domains`-fane ([Adding Domain Aliases in Atomic](https://support.pagely.com/hc/en-us/articles/200237610-Adding-Domain-Aliases-in-Atomic)), f.eks. `www.example.com`, skal du også tilføje hver alias på domænekonfigurationssiden.
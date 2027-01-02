Comment-widgetet indlæser kun en udvidelse, når dens script kommer fra et sted, som din konto tillader. Ellers springes udvidelsen over, og
resten af widgetet indlæses normalt.

En udvidelse indlæses, når dens `path` er en af følgende:

- På et domæne, der er konfigureret for din konto, på siden <a href="https://fastcomments.com/auth/my-account/configure-domains" target="_blank">My Domains</a>.
- Et script, du har tilføjet til dine tilladte scripts.
- På et domæne, du har tilføjet til dine tilladte domæner, eller et subdomæne af det.
- På `localhost`, til udvikling.

#### Tilladelse af scripts og domæner

Hvis du hoster dine udvidelser et andet sted end dit eget site, f.eks. på et CDN, skal du tilføje det sted på
siden <a href="https://fastcomments.com/auth/my-account/extension-sources" target="_blank">Extension Sources</a>. Denne side findes ikke i
dashboard-menuen. Du kan også finde den ved at skrive `extension` i søgefeltet øverst i dashboardet. Du skal være kontoadministrator
for at åbne den.

[app-screenshot-start url='/auth/my-account/extension-sources'; selector = '.content'; alt='Extension Sources-siden med en liste over tilladte scripts og en liste over tilladte domæner, hver med et felt til at tilføje flere'; title='Extension Sources' app-screenshot-end]

Der er to lister:

- **Allowed Scripts** tillader ét script via dets fulde `https`-adresse, f.eks. `https://cdn.jsdelivr.net/gh/my-company/my-extension@1.0.0/my-extension.min.js`.
  Query-strengen ignoreres, så du stadig kan tilføje noget som `?v=2` til `path` for at omgå caches.
- **Allowed Domains** tillader alle scripts på et domæne og dets subdomæner, f.eks. `static.example.com`.

Hver liste kan have op til 100 poster. De faktureres ikke som domæner, og comment-widgetet kan ikke bruges på dem, medmindre de også er
konfigureret under My Domains.

Ændringer kan tage op til et minut at træde i kraft.

#### Offentlige CDN'er

Udvidelser kan læse og ændre alt i comment-widgetet, så tillad kun steder, du stoler på.

Offentlige CDN'er og filhosts som `cdn.jsdelivr.net`, `unpkg.com` og `raw.githubusercontent.com` kan ikke tilføjes som domæne, fordi enhver
kan udgive et script der. Tilføj i stedet adressen på dit script til Allowed Scripts, og inkluder en version i den, hvis CDN'et understøtter det.

#### Brug af API'et

Begge lister er en del af `Tenant`-objektet, som `allowedExtensionScripts` og `allowedExtensionDomains`. Du kan angive dem, når du
<a href="/guide-api.html#tenant-post">opretter</a> eller <a href="/guide-api.html#tenant-patch">opdaterer</a> en tenant.

#### Min udvidelse indlæses ikke

Kontrollér at:

- `path` starter med `https://`.
- Domænet i `path` er konfigureret for din konto, eller at scriptet eller dets domæne er opført på Extension Sources-siden.
- `tenantId` i widget-konfigurationen er den konto, du tilføjede det til.
- Adressen i Allowed Scripts har samme sti som den, du bruger, inklusive store og små bogstaver.
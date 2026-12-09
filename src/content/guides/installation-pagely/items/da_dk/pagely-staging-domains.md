FastComments-widgeten indlæses kun på domæner, der er angivet på [domænekonfigurationssiden](https://fastcomments.com/auth/my-account/configure-domains) i din konto. Tilføj alle domæner, som siden åbnes på, inklusive produktions-, staging- og preview-hostnames.

#### Preview-URL'er

En app uden et primært domæne serveres på et `*.pressdns.com`-subdomæne i preview-tilstand, og al caching er deaktiveret på preview-URL'er ([Understanding Preview Mode](https://support.pagely.com/hc/en-us/articles/360034968292-Understanding-Preview-Mode)). For at teste FastComments på en preview-URL skal du tilføje det hostname på domænekonfigurationssiden.

#### Staging-sider

En Pagely staging-side er en separat app med sit eget primære domæne, typisk et subdomæne som `staging.example.com` ([Creating a Staging Environment](https://support.pagely.com/hc/en-us/articles/115001622571-Creating-a-Staging-Environment)). Tilføj staging-domænet på domænekonfigurationssiden.

[Pagely Sync](https://support.pagely.com/hc/en-us/articles/203115924-Cloning-WordPress-Sites-with-Pagely-Sync) kopierer både filerne og databasen, så en staging-side, der er klonet fra produktion, bevarer FastComments-pluginets indstillinger og den token, der forbinder pluginet til din FastComments-konto. Staging-siden indlæser de samme kommentartråde som produktionen, fordi pluginet identificerer hver tråd via WordPress-post-ID'et.

Fra version 3.20.0 registrerer pluginet, at siden kører på en anden adresse end den, den blev forbundet på. Det stopper synkroniseringen af kommentarer og brugere på den side og viser en besked i WordPress-administrationen med tre valgmuligheder:

- `This is a copy`: synkronisering forbliver slået fra, og kommentarer er skrivebeskyttede på denne side. Brug dette til en staging-side.
- `The site moved`: forbindelsen flyttes til denne adresse, og synkroniseringen genoptages her. Siden på den gamle adresse stopper synkroniseringen.
- `This is a new site`: siden afbrydes fra FastComments, og opsætningen starter forfra. Kommentarer i WordPress bevares.

Indtil en administrator vælger, kan besøgende på staging-siden stadig skrive kommentarer, og disse kommentarer vises på produktionssiden. Undtagelsen er en side, hvor WordPress rapporterer en miljøtype andet end `production`. Der er kommentarerne skrivebeskyttede, indtil der er valgt. Vælg `This is a copy` efter hver kloning til en ny staging-adresse.

For at holde en side pauseret uanset dens adresse skal du tilføje `define('FASTCOMMENTS_SAFE_MODE', true);` til dens `wp-config.php`. Synkronisering forbliver slået fra, og kommentarer er skrivebeskyttede, indtil linjen fjernes.

#### Domænealiasser

Hvis siden svarer på yderligere domæner, der er tilføjet i Atomic under appens `Domains`-fane ([Adding Domain Aliases in Atomic](https://support.pagely.com/hc/en-us/articles/200237610-Adding-Domain-Aliases-in-Atomic)), f.eks. `www.example.com`, skal du også tilføje hver alias på domænekonfigurationssiden.
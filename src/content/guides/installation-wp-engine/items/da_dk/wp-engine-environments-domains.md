FastComments-widgetten indlæses kun på domæner, der er angivet på [domænekonfigurationssiden](https://fastcomments.com/auth/my-account/configure-domains) i din konto. Tilføj alle domæner, som siden åbnes på.

#### Miljødomæner

Et WP Engine-site kan have Production-, Staging- og Development-miljøer. Hvert miljø har et standarddomæne i formatet `environmentname.wpenginepowered.com` ([Manage Sites and Environments](https://wpengine.com/support/environments/)). Tilføj følgende på domænekonfigurationssiden:

- De brugerdefinerede domæner for produktionsmiljøet, f.eks. `example.com` og `www.example.com`.
- `environmentname.wpenginepowered.com`-domænet for hvert staging- eller development-miljø, hvor pluginnet er aktivt.
- `environmentname.wpenginepowered.com`-domænet for produktion, hvis sitet åbnes på det domæne, før et brugerdefineret domæne peger på det.

#### Kopiering af miljøer

En kopi oprettet med `Push to` eller `Pull from` i User Portal inkluderer databasen, når du vælger `Full`, eller `Custom` med databasetabeller valgt ([Copy an Environment](https://wpengine.com/support/copy-site/)). Databasen indeholder FastComments-pluginnets indstillinger og den token, der forbinder pluginnet med din FastComments-konto. Et staging-miljø kopieret fra produktion indlæser de samme kommentartråde som produktion, fordi pluginnet identificerer hver tråd via WordPress-post-ID'et.

Siden version 3.20.0 opdager pluginnet, at sitet kører på en anden adresse end den, det blev forbundet på. Det stopper synkroniseringen af kommentarer og brugere i det miljø og viser en besked i WordPress-administrationen med tre valgmuligheder:

- `This is a copy`: synkronisering forbliver slået fra, og kommentarer er skrivebeskyttede i dette miljø. Brug dette til staging- og development-miljøer.
- `The site moved`: forbindelsen flyttes til denne adresse, og synkroniseringen genoptages her. Sitet på den gamle adresse stopper synkroniseringen.
- `This is a new site`: sitet afbrydes fra FastComments, og opsætningen starter forfra. Kommentarer i WordPress gemmes.

Indtil en administrator vælger, kan besøgende på kopien stadig sende kommentarer, og disse kommentarer vises på produktionssitet. Undtagelsen er et miljø, hvor WordPress rapporterer en miljøtype andet end `production`. Kommentarer er skrivebeskyttede der, indtil der er valgt. Vælg `This is a copy`, efter du første gang har kopieret produktion til et miljø.

Ændring af WordPress-adressen for produktionsmiljøet fra dets `environmentname.wpenginepowered.com`-domæne til et brugerdefineret domæne, efter pluginnet blev forbundet, er også en adresseændring. Kommentarer fortsætter med at fungere på produktionsmiljøet i mellemtiden. Vælg `The site moved` for at genoptage synkroniseringen.

For at holde et miljø pauset uanset dets adresse skal du tilføje `define('FASTCOMMENTS_SAFE_MODE', true);` til dets `wp-config.php`. Synkronisering forbliver slået fra, og kommentarer er skrivebeskyttede, indtil linjen fjernes.

WP Engine-konfigurationer som cache-eksklusioner kopieres ikke mellem miljøer. Tjek `Alternate cron`-kontakten på hvert miljø separat.
En WordPress VIP-applikation har ét produktionsmiljø og kan have ikke-produktionsmiljøer. Hvert nyt miljø har et bekvemmelighedsdomæne, et subdomæne af `go-vip.net` eller `go-vip.co`. Et ikke-produktionsmiljø kan beholde sit bekvemmelighedsdomæne eller bruge et brugerdefineret domæne. Et produktionsmiljø skal have et brugerdefineret domæne for at kunne lanceres ([Convenience domain](https://docs.wpvip.com/domains/convenience-domains/)).

#### Data Sync

En datasynkronisering kopierer hele databasen fra ét miljø til et andet og erstatter kildemiljøets domæner med destinationens ([Data sync between environments](https://docs.wpvip.com/databases/data-sync-between-environments/)). Databasen indeholder FastComments-pluginets indstillinger og den token, der forbinder pluginet til din FastComments-konto. Et miljø, der er synkroniseret fra produktion, indlæser de samme kommentartråde som produktion, fordi pluginet identificerer hver tråd via WordPress-postens ID.

Siden version 3.20.0 opdager pluginet, at sitet kører på en anden adresse end den, det var forbundet på. Denne detektion påvirkes ikke af domæneudskiftningen. Pluginet stopper synkroniseringen af kommentarer og brugere i det miljø og viser en besked i WordPress-administratoren med tre valgmuligheder:

- `This is a copy`: synkronisering forbliver slået fra, og kommentarer er skrivebeskyttede i dette miljø. Brug dette til ikke-produktionsmiljøer.
- `The site moved`: forbindelsen flyttes til denne adresse, og synkroniseringen genoptages her. Sitet på den gamle adresse stopper synkroniseringen.
- `This is a new site`: sitet afbrydes fra FastComments, og opsætningen starter forfra. Kommentarer i WordPress bevares.

Indtil der træffes et valg, er kommentarer skrivebeskyttede i ikke-produktionsmiljøer. `wp_get_environment_type()` returnerer `development`, `staging` eller `local` der, og pluginet gør kommentarer skrivebeskyttede på en ændret adresse i enhver miljøtype undtagen `production`.

Valget gemmes i miljøets database. Den næste datasynkronisering fra produktion overskriver det, og beskeden vises igen.

#### Hold ikke-produktionsmiljøer skrivebeskyttede

For at sætte FastComments på pause i alle ikke-produktionsmiljøer uden at skulle vælge efter hver datasynkronisering skal du definere `FASTCOMMENTS_SAFE_MODE` i `/vip-config/vip-config.php`:

[inline-code-attrs-start title = '/vip-config/vip-config.php'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
if ( defined( 'VIP_GO_APP_ENVIRONMENT' ) && 'production' !== VIP_GO_APP_ENVIRONMENT ) {
    define( 'FASTCOMMENTS_SAFE_MODE', true );
}
[inline-code-end]

Med denne konstant sat til `true` er synkronisering slået fra, eksisterende kommentarer vises som skrivebeskyttede, og beskeden er ikke nødvendig. FastComments-opsætningen kan ikke fuldføres i et miljø, hvor konstanten er `true`.

#### Test af kommentarindlæg i et ikke-produktionsmiljø

For at teste at sende kommentarer skal du lade `FASTCOMMENTS_SAFE_MODE` være udefineret i det miljø. Hvis dets database blev kopieret fra et tilsluttet produktionsmiljø, skal du vælge `This is a new site`. Kør derefter opsætningen og tilslut miljøet til en separat FastComments-konto, så testkommentarer ikke tilføjes til produktionsmiljøets kommentartråde.

#### Lancering af et site

Når man sætter et brugerdefineret domæne som primært domæne i VIP Dashboard, erstattes bekvemmelighedsdomænet i databasen. Hvis pluginet blev tilsluttet, mens produktionsmiljøet brugte sit bekvemmelighedsdomæne, er dette en adresseændring. Besøgende kan stadig sende kommentarer i produktionsmiljøet, men synkroniseringen sættes på pause. Vælg `The site moved` i WordPress-administratoren for at genoptage den.
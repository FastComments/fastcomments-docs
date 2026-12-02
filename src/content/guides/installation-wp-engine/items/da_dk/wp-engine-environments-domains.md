FastComments-widgeten indlæses kun på domæner, der er angivet på [domænekonfigurationssiden](https://fastcomments.com/auth/my-account/configure-domains) i din konto. Tilføj alle domæner, som siden åbnes på.

#### Miljødomæner

Et WP Engine-site kan have Production-, Staging- og Development-miljøer. Hvert miljø har et standarddomæne i formatet `environmentname.wpenginepowered.com` ([Manage Sites and Environments](https://wpengine.com/support/environments/)). Tilføj følgende på domænekonfigurationssiden:

- De brugerdefinerede domæner for produktionsmiljøet, f.eks. `example.com` og `www.example.com`.
- `environmentname.wpenginepowered.com`-domænet for hvert staging- eller development-miljø, hvor pluginnet er aktivt.
- `environmentname.wpenginepowered.com`-domænet for produktion, hvis sitet åbnes på det domæne, før et brugerdefineret domæne peger på det.

#### Kopiering af miljøer

En kopi lavet med `Push to` eller `Pull from` i User Portal inkluderer databasen, når du vælger `Full`, eller `Custom` med databasetabeller valgt ([Copy an Environment](https://wpengine.com/support/copy-site/)). Databasen indeholder FastComments-pluginnets indstillinger, så et staging-miljø kopieret fra produktion bruger samme FastComments-konto og indlæser de samme kommentartråde som produktion, fordi pluginnet identificerer hver tråd via WordPress-post-ID'et. Kommentarer, der sendes på staging, vises på produktionssitet. Fjern testkommentarer fra FastComments' moderationsside efter test.

Den kopierede database indeholder også tokenet, der forbinder pluginnet til FastComments, så kopien kører sin egen kommentarsynkronisering med samme konto. Deaktivér pluginnet på staging- og development-miljøer, når det ikke testes. Deaktivering fjerner tokenet fra det pågældende miljøs database og stopper synkroniseringen der. Det ændrer ikke produktionssitet.

WP Engine-konfigurationer såsom cache-undtagelser kopieres ikke mellem miljøer. Tjek `Alternate cron`-kontakten på hvert miljø separat.
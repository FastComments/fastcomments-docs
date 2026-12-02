#### Kinsta-domæner

FastComments indlæses kun på domæner, der er angivet på [domænekonfigurationssiden](https://fastcomments.com/auth/my-account/configure-domains) på din konto. Tilføj hvert domæne, som sitet serveres fra:

- Sitets brugerdefinerede domæne, f.eks. `example.com`.
- Det midlertidige domæne, `sitename.kinsta.cloud`, hvis besøgende eller testere bruger det. Det er angivet i MyKinsta under sitets `Domains`-side.
- Domæner for staging-miljøer, hvis du tester FastComments på staging. Standard staging-miljøer bruger `stg-sitename-environmentname.kinsta.cloud`, og premium staging-miljøer bruger `env-sitename-environmentname.kinsta.cloud`. Ældre staging-miljøer kan bruge `staging-sitename.kinsta.cloud`.

#### Staging-miljøer

Et Kinsta staging-miljø er en kopi af livesitet. Kinstas fuldside-cache er deaktiveret på staging som standard, og serverens cron-job fra live-miljøet er ikke aktive på staging ([Kinsta Docs: Staging Environments](https://kinsta.com/docs/wordpress-hosting/staging-environment/)).

Når et staging-miljø oprettes fra et livesite, der allerede kører FastComments, indeholder den kopierede database pluginens indstillinger og den token, der forbinder den til din FastComments-konto.

Pluginnet identificerer en posts kommentartråd via dets post-ID, ikke via domæne. En post på en staging-kopi af sitet viser samme kommentartråd som posten på live, og kommentarer, der sendes på staging, vises på live. Slet testkommentarer i FastComments' moderationsdashboard.

Den kopierede token gør det muligt for staging-sitet at køre sin egen kommentarsynkronisering med samme konto. Deaktiver pluginnet på staging, når det ikke testes. Deaktivering fjerner token fra staging-databasen og stopper synkroniseringen der. Det ændrer ikke livesitet.

#### Skub staging til live

Kinsta kan skubbe filer, databasen eller begge dele fra staging til live. Skubning af databasen erstatter live-databasen, og kommentarer og andre ændringer, der er foretaget på livesitet, siden staging-miljøet blev oprettet, går tabt.

For at flytte FastComments-pluginnet fra staging til live, skal du kun skubbe `Files`, derefter aktivere pluginnet og køre FastComments-opsætningen på livesitet. Når opsætningen køres på live, uploades livesitets aktuelle kommentarer.
#### Platformdomæner

Hvert Pantheon-miljø serveres på et platformdomæne:

- Dev: `dev-<site>.pantheonsite.io`
- Test: `test-<site>.pantheonsite.io`
- Live: `live-<site>.pantheonsite.io`
- Multidev: `<env>-<site>.pantheonsite.io`

FastComments indlæses kun på domæner, der er angivet på [domænekonfigurationssiden](https://fastcomments.com/auth/my-account/configure-domains) for din konto. Tilføj Live-sittets brugerdefinerede domæne samt hvert platformdomæne, hvor du ser sitet med FastComments aktiveret.

#### Kode og indhold mellem miljøer

Kode flyttes op fra Dev til Test til Live via deploys. Indhold flyttes ned: hvert miljø har sin egen database og sine egne filer, og Test og Dev kan opdateres med en kopi af Lives database. FastComments-pluginet eller -modulet skal derfor aktiveres eller aktiveres i hvert miljø, og dets indstillinger gemmes pr. miljø.

Når Test eller Dev modtager en kopi af Lives database, indeholder kopien de FastComments-indstillinger, der er gemt på Live.

#### Kommentartråde på Dev og Test

En sides kommentartråd identificeres via content ID, ikke via domæne. WordPress-pluginet bruger post-ID'et, og Drupal-modulet bruger `drupal-<entity type>-<entity ID>`, medmindre feltet angiver en brugerdefineret identifikator. Når Dev eller Test har en kopi af Lives database og bruger samme FastComments-konto, viser et opslag på Dev eller Test samme kommentartråd som på Live, og kommentarer, der sendes der, vises på Live. Slet testkommentarer i FastComments' moderationsdashboard.

I WordPress indeholder den kopierede database også tokenet, der forbinder pluginet til FastComments, så Dev- eller Test-sitet kører sin egen kommentarsynkronisering med samme konto. Deaktivér pluginet på Dev og Test, når det ikke testes. Deaktivering fjerner tokenet fra det pågældende miljøs database og stopper synkroniseringen der. Det ændrer ikke Live.

#### Sovende miljøer

Pantheon Cron kører ikke på miljøer, der er inaktive og er lukket ned. I WordPress kører pluginets synkronisering ikke i et miljø, mens det er lukket ned. Widgetten afhænger ikke af cron.
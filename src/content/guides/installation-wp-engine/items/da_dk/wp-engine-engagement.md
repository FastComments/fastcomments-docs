Widgetten sender sine anmodninger til FastComments-servere, så kommentaraktivitet vises ikke i trafikstatistikken eller adgangsloggene for WP Engine-sitet. Den rapporteres i din FastComments-konto.

#### Måling af kommentaraktivitet

[Analytics-siden](https://fastcomments.com/auth/my-account/analytics) rapporterer følgende for kontoen:

- `Users Online`: antallet af besøgende, der i øjeblikket ser sider, som indeholder widgetten. Denne værdi er live.
- `Top Pages`: siderne med flest kommentarer. `Sort by users online` sorterer listen efter aktuelle besøgende i stedet.
- `Page Loads`: antallet af gange, en side med widgetten blev åbnet, pr. dag.
- `Comments Left`: alle indsendte kommentarer, pr. dag, inklusive ikke-godkendte kommentarer og spam.
- `Votes Left`: stemmer på kommentarer, pr. dag.
- `Accounts Created`: kommentatorer, der kommenterede på sitet for første gang, og nye SSO-brugere, pr. dag.

De daglige målinger er forsinket med op til ét minut. Se [Site Analytics](/guide-analytics.html#analytics-site).

Sammenlignes `Comments Left` med `Page Loads`, fås andelen af opslagsvisninger, der resulterer i en kommentar.

Digest-e-mailen, der sendes til administratorer og moderatorer, indeholder også antallet af nye kommentarer, godkendte kommentarer, spamkommentarer og nye brugere for perioden.

#### Visning af aktivitet på sitet

Pluginnet erstatter WordPress-kommentartællingen, der vises ved siden af hvert opslag i opslagslister, med en tælling fra FastComments. Tællingerne indlæses med én anmodning pr. side, efter siden er indlæst, så en cachet arkivside viser aktuelle tællinger.

Tre widgets viser aktivitet fra hele sitet. Hver er tilgængelig som en shortcode og som en widget under `Appearance > Widgets`:

- `[fastcomments_recent_comments]` viser de nyeste kommentarer. Se [Recent Comments Widget](/guide-installation-wordpress.html#wordpress-recent-comments-widget).
- `[fastcomments_recent_discussions]` viser opslagene med den nyeste kommentaraktivitet. Se [Recent Discussions Widget](/guide-installation-wordpress.html#wordpress-recent-discussions-widget).
- `[fastcomments_top_pages]` viser de mest kommenterede opslag. Se [Top Pages Widget](/guide-installation-wordpress.html#wordpress-top-pages-widget).

Disse widgets indlæser deres indhold i browseren, så de viser aktuelle data på sider, der serveres fra WP Engine-sidemellemlageret.

#### Få kommentatorer tilbage

FastComments underretter kommentatorer via e-mail, når nogen svarer på deres kommentar eller nævner dem. Kommentatorer kan også abonnere på et opslag og modtage nye kommentarer straks, i en timeoversigt eller i en daglig oversigt. Loggede kommentatorer ser notifikationer under klokke-ikonet i widgetten. Se [Notifikationer](/guide-notifications.html).

Notifikations-e-mails sendes af FastComments og bruger ikke e-mailkonfigurationen for WordPress-sitet.

Nye kommentarer, stemmer og svar vises live for besøgende, der har opslaget åbent, uden at siden genindlæses.

#### Reducering af trinene til at kommentere

Når pluginnets SSO-indstilling er aktiveret, kan besøgende, der er logget ind på WordPress, kommentere med deres WordPress-konto og opretter ikke en separat konto. SSO aktiveres under `SSO Settings` på FastComments-pluginsiden. Se [Membership-Only Sites (SSO)](/guide-installation-wordpress.html#wordpress-membership-sites) og bemærkningerne om loggede brugere i Page Cache-sektionen i denne vejledning.

#### Afstemninger

Med `Enable Polls` slået til i widgettilpasningsindstillingerne tilføjes en afstemningsknap til kommentarværktøjslinjen. Resultaterne opdateres live for alle, der ser opslaget. Se [afstemningsdokumentationen](/guide-polls.html).
Som standard leveres FastComments med trænbar spamdetektion.

Efterhånden som du modererer kommentarer og markerer dem som **Spam**, eller markerer kommentarer, der automatisk er fundet som **Spam**, som **Not Spam**, vil spamdetektionssystemet lære af disse handlinger for mere præcist at afgøre, hvad du ønsker skal være spam.

Kommentarer, der er markeret som **Spam**, bliver ikke automatisk godkendt, så de vises ikke, før de eksplicit er markeret som **Not Spam**.

Spamdetektion kan deaktiveres via siden Comment Moderation Settings.

### Forskellige spamdetektorer

FastComments understøtter tre måder at detektere spam på:

1. En traditionel Naïve-Bayes-klassifikator, der løbende trænes, og som deles på tværs af alle FastComments.com-tenants.
2. En traditionel Naïve-Bayes-klassifikator, der løbende trænes, og som er **isoleret** til din tenant.
3. Brug af en LLM (large language model).

Alle har adgang til de delte og isolerede Naïve-Bayes-klassifikatorer.

LLM-muligheden kan vælges på siden Comment Moderation Settings, hvis du er på Flex, som fakturerer baseret på antallet af brugte tokens, eller på Unlimited, som inkluderer den.

### Trust Factor

FastComments justerer spamfilteret for en bruger baseret på, hvor meget der stoles på vedkommende for det givne site.

For eksempel, hvis administratorer har fastgjort mange af deres kommentarer, er de sandsynligvis en meget betroet bruger. Eller hvis de har været medlem af sitet i lang tid og har mange kommentarer, kan deres trust factor også være høj.

### SSO

Kommentarer, der er indsendt af SSO-brugere, kan betragtes som spam og kontrolleres som sådan. Undtagelsen er, hvis SSO-brugeren har samme e-mail som en tenant-bruger, der har en eller flere af følgende tilladelser:

- Account Owner
- Super Admin
- Comment Moderator Admin

SSO-brugere med disse tilladelser får ikke deres kommentarer kontrolleret for spam.

### Gentagne beskeder

FastComments vil detektere og forhindre gentagne beskeder. Det vil også detektere gentagne beskeder, der ligner hinanden meget, for at hjælpe med at forhindre spam. Dette kan ikke deaktiveres, da det forhindrer vores platform i at blive brugt til misbrug. Hvis du har en høj trust factor, tages dette i betragtning ved forebyggelse af gentagne beskeder.
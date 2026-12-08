Sites, der stadig kører Joomla 3.9 eller 3.10, bruger en separat pakke, FastComments for Joomla 3. Den har de samme funktioner, indstillinger og tråd-identifikatorer som pakken til Joomla 4.4 og senere, og den erstatter også K2's egne kommentarer på K2-elementer.

Den kræver Joomla 3.9 eller 3.10 og PHP 5.6 eller senere. K2 er valgfri.

## Installér Joomla 3-pakken

1. Download `pkg_fastcomments-joomla3-<version>.zip` fra den [seneste Joomla 3-udgivelse](https://github.com/FastComments/fastcomments-joomla-legacy/releases/latest).
2. I Joomla-administrationen skal du gå til `Extensions > Manage > Install` og uploade ZIP-filen.
3. Følg linket i bekræftelsesbeskeden til indstillingerne for **Content - FastComments**, indtast din Tenant ID, og gem.

Pakken installerer pluginet **Content - FastComments**, et **K2 - FastComments**-plugin og de samme fire moduler. Begge plugins er aktiveret ved installation. Nye versioner vises under `Extensions > Manage > Update`.

## K2-elementer

Med K2 installeret vises FastComments i stedet for K2's egne kommentarer på hvert K2-element, og kommentarantal vises i K2-listinger. K2-pluginet bruger indstillingerne fra **Content - FastComments** og følger K2's egne **Comments**-indstillinger for hver kategori og hvert element: et element med kommentarer slået fra får hverken widget eller antal. Side-synkronisering og forfatter-e-mails fungerer for K2-elementer, som de gør for artikler.

Fanen **K2** i **Content - FastComments** angiver hvert elements tråd-identifikator. **Item ID**, som er standarden, navngiver tråden efter det blotte K2-element-ID, f.eks. `9263`. Disqus- og JComments K2-pluginene bruger den samme identifikator. **k2-item-ID** navngiver den i stedet `k2-item-9263`.

## Flytning af K2-kommentarer fra Disqus

Hvis dine K2-elementer brugte Disqus-pluginet, skal du lade **K2 Thread Identifier** stå på **Item ID**. Importér derefter din Disqus-eksport under [Import](https://fastcomments.com/auth/my-account/manage-data/import) i din FastComments-konto og markér **Use Disqus Identifiers instead of page URLs**. Hvert K2-element viser derefter sine gamle Disqus-kommentarer.

## Opgradering til Joomla 4.4 eller senere

Joomla 3-pakken fortsætter med at fungere, efter at sitens kerne er opgraderet til Joomla 4.4, og Joomla tilbyder derefter pakken til Joomla 4.4 og senere under `System > Update > Extensions`. Du kan også [downloade den](https://github.com/FastComments/fastcomments-joomla/releases/latest) og installere den over Joomla 3-pakken. Den bevarer plugin-indstillingerne, og artiklerne beholder deres tråd-identifikatorer og kommentarer.

<sup>Bemærk!</sup> K2 kører kun på Joomla 3, så K2-elementer skal have et nyt hjem, f.eks. som Joomla-artikler, før opgraderingen. For at bevare et elements kommentarer efter flytning skal du angive den nye artikels **Thread Identifier** til elementets gamle identifikator.

Kildekoden og udgivelserne findes på [github.com/FastComments/fastcomments-joomla-legacy](https://github.com/FastComments/fastcomments-joomla-legacy).
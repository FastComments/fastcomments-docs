Zodra de FastComments-installatie is voltooid, worden reacties niet langer naar WordPress verzonden. De widget verstuurt elke reactie vanuit de browser van de bezoeker naar FastComments, waar deze op spam wordt gecontroleerd voordat deze wordt weergegeven.

#### Native WordPress-reactie-eindpunten

De plugin blokkeert de twee native manieren om een reactie naar WordPress te verzenden. Verzoeken aan `wp-comments-post.php` en het aanmaken van reacties via de WordPress REST API worden geweigerd met een `403`-antwoord. Bots die rechtstreeks naar deze eindpunten posten, voegen geen rijen meer toe aan de tabel `wp_comments`.

Spamplugins die het native WordPress-reactieformulier filteren, zoals Akismet, controleren geen reacties die via FastComments zijn geplaatst. Spamfiltering wordt in plaats daarvan door FastComments gedaan.

#### Geïmporteerde reacties vanuit WordPress

De import tijdens de installatie behoudt de status die elke reactie in WordPress had:

- Reacties die in WordPress als spam zijn gemarkeerd, worden als spam geïmporteerd en blijven verborgen.
- Reacties die in behandeling zijn voor moderatie worden als niet goedgekeurd geïmporteerd en blijven verborgen.
- Reacties in de prullenbak worden niet geïmporteerd.

#### Spamdetectie

Spamdetectie is standaard ingeschakeld en wordt uitgevoerd wanneer een reactie wordt geplaatst. Een reactie die als spam wordt gedetecteerd, blijft verborgen totdat een moderator deze markeert als `Not Spam`. Reacties van beheerders en moderators worden niet gecontroleerd.

De detector leert van moderatie. Het markeren van een reactie als `Spam`, of het markeren van een gedetecteerde reactie als `Not Spam`, traint de detector. De instelling `Spam Filter` bepaalt welke detector wordt gebruikt:

- `Naïve Bayes (Shared)`: een classifier die wordt getraind door alle FastComments-accounts.
- `Naïve Bayes (Isolated)`: een classifier die alleen wordt getraind door de moderatieacties in jouw account.
- `LLM`: een groot taalmodel. Deze optie is beschikbaar op Flex, waar het wordt gefactureerd op basis van gebruikte tokens, en op Unlimited, waar het is inbegrepen.

FastComments houdt ook een trustfactor bij voor elke reagerende gebruiker op de site, op basis van factoren zoals hoe lang deze al reageert, hoeveel reacties deze heeft en of de reacties zijn vastgezet. Het spamfilter is minder streng voor reagerende gebruikers met een hoge trustfactor.

De detectors en de trustfactor worden beschreven in [Spam Detection](/guide-moderation.html#spam-detection).

#### Instellingen bij veel spam

De volgende instellingen staan op de pagina [Comment Moderation Settings](https://fastcomments.com/auth/my-account/moderate-comments/settings):

- `Block Spam` wijst een reactie die eruitziet als spam af en vraagt de reagerende gebruiker deze aan te passen. De reactie wordt niet opgeslagen en komt niet in de moderatiewachtrij.
- `How to Handle Repeat Comments` staat herhaalde reacties toe, blokkeert ze, of markeert ze als spam en houdt ze vast voor moderatie.
- `Only Auto Approve Verified Comments` verbergt reacties van reagerende gebruikers die hun e-mailadres niet hebben geverifieerd, totdat een moderator ze goedkeurt.
- `Automatically Remove Unverified Comments` verwijdert reacties die na een door jou gekozen periode nog steeds niet zijn geverifieerd. Niet-geverifieerde reacties die door een moderator zijn goedgekeurd, worden bewaard.
- `Automatically Send Profane Comments to Spam` verbergt reacties die overeenkomen met de woordenzwartelijst en markeert ze als spam, in plaats van de gevonden woorden te maskeren.

#### Spam en de paginacache

Reacties worden door de widget in de browser geladen en maken geen deel uit van de HTML die WP Engine cachet. Een reactie die als spam wordt gemarkeerd of wordt verwijderd, verdwijnt van de pagina zonder dat de cache hoeft te worden gewist.
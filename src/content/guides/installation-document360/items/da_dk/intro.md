Denne guide tilføjer FastComments live-kommentarwidget til artiklerne på et Document360 knowledge base-site, ved hjælp af sitets brugerdefinerede JavaScript-indstilling.

Et Document360 knowledge base-site er en single page application. Når en læser åbner en anden artikel, udskiftes kun artikelindholdet, og siden genindlæses ikke. Koden i denne guide kører på Document360s `articleload`-event, så hver artikel viser sin egen kommentartråd.

Tilføjelse af brugerdefineret JavaScript kræver en brugerkonto med administratoradgang til Knowledge base-portalen.

Document360 har indbyggede integrationer til Disqus- og Commento-kommentarsystemerne. Hvis en af dem er aktiveret, skal den slås fra som beskrevet i [Trin 1](#document360-turn-off-existing-comments).

Denne guide kræver en FastComments-konto. [Du kan oprette en konto her.](https://fastcomments.com/auth/tenant-signup?packageId=flex)
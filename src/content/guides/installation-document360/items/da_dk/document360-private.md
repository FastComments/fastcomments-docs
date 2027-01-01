Dokument360s `Private` og `Mixed` læseradgangsindstillinger styrer, hvem der kan åbne en artikel. De styrer ikke adgangen til artiklens kommentarer, som gemmes i FastComments. Som standard er kommentardata i FastComments offentligt tilgængelige.

Koden i denne guide sender ikke den loggede Document360-læser videre til FastComments. Læsere af en privat vidensbase kommenterer på samme måde som læsere af en offentlig.

FastComments kan autentificere kommentatorer med Single Sign-On (SSO) og kan begrænse læsning og skrivning af kommentarer til SSO-brugere. Sikker SSO kræver en server, der opretter en signeret payload for hver bruger. FastComments leverer ikke en færdiglavet SSO-integration til Document360.

Se [SSO-dokumentationen](/guide-customizations-and-configuration.html#sso) og [Require SSO To View Comments](/guide-customizations-and-configuration.html#sso-require-to-view-comments).
Dette er "for lang - læste ikke"-versionen af Joomla-instruktionerne.

1. Download `pkg_fastcomments-<version>.zip` fra den [seneste udgivelse](https://github.com/FastComments/fastcomments-joomla/releases/latest).
2. I Joomla-administratoren skal du gå til `System > Install > Extensions` og uploade ZIP-filen.
3. Følg linket i bekræftelsesbeskeden til plugin-indstillingerne. Pluginnet er aktiveret ved installation.
4. Indtast dit Tenant ID fra [Settings > API/SSO](https://fastcomments.com/auth/my-account/api) ([EU](https://eu.fastcomments.com/auth/my-account/api)) og gem.
5. Åbn en vilkårlig artikel på dit websted. Kommentarer vises under indholdet.

For at logge Joomla-brugere ind i kommentarerne skal du også indtaste din API Secret og sætte **SSO Mode** til **Secure**. Pakken installerer også fire moduler (Widget, Recent Comments, Recent Discussions og Top Pages), som du kan placere i en vilkårlig template-position.

Kildekoden og udgivelserne findes på [github.com/FastComments/fastcomments-joomla](https://github.com/FastComments/fastcomments-joomla).
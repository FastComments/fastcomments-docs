Document360 подешавања приступа читаоцу `Private` и `Mixed` контролишу ко може да отвори чланак. Она не контролишу приступ коментарима, који се чувају у FastComments-у. Подразумевано, подаци о коментарима у FastComments-у су јавно доступни.

Код у овом водичу не прослеђује пријављеног Document360 читаоца FastComments-у. Читаоци приватне базе знања коментаришу на исти начин као читаоци јавне.

FastComments може да аутентификује коментаторе помоћу Single Sign-On (SSO), и може да ограничи читање и писање коментара на SSO кориснике. Безбедан SSO захтева сервер који креира потписани payload за сваког корисника. FastComments не пружа готову SSO интеграцију за Document360.

Погледајте [SSO документацију](/guide-customizations-and-configuration.html#sso) и [Require SSO To View Comments](/guide-customizations-and-configuration.html#sso-require-to-view-comments).
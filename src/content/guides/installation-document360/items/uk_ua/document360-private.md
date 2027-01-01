Параметри доступу читачів `Private` та `Mixed` у Document360 визначають, хто може відкрити статтю. Вони не керують доступом до коментарів статті, які зберігаються у FastComments. За замовчуванням дані коментарів у FastComments є загальнодоступними.

Код у цьому посібнику не передає авторизованого читача Document360 до FastComments. Читачі приватної бази знань коментують так само, як і читачі публічної.

FastComments може автентифікувати коментаторів за допомогою Single Sign-On (SSO) та може обмежити читання й написання коментарів лише користувачами SSO. Безпечний SSO потребує сервера, який створює підписаний payload для кожного користувача. FastComments не надає готової інтеграції SSO для Document360.

Дивіться [документацію SSO](/guide-customizations-and-configuration.html#sso) та [Require SSO To View Comments](/guide-customizations-and-configuration.html#sso-require-to-view-comments).
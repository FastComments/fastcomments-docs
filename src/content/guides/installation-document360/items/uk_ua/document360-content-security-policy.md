Document360 має необов'язкове налаштування Content Security Policy (CSP), яке обмежує зовнішні ресурси, що може завантажувати сайт бази знань. Якщо воно увімкнено, додайте домени FastComments до політики. Якщо воно не увімкнено, змін не потрібно.

1. У порталі бази знань перейдіть до `Settings` > `Knowledge base site` > `Security`.
2. Додайте `https://cdn.fastcomments.com` до поля `Script source`.
3. Додайте `https://fastcomments.com` до поля `Frame source`.
4. Натисніть `Save`.

Кілька доменів у полі розділяйте комами.

Для облікових записів FastComments у регіоні ЄС використовуйте натомість `https://cdn-eu.fastcomments.com` та `https://eu.fastcomments.com`.

Якщо віджет не з'являється, відкрийте консоль розробника браузера на сторінці статті та перевірте наявність повідомлень, що згадують `Content-Security-Policy`.
Neocities надсилає заголовок `Content-Security-Policy` з кожною сторінкою. Цей заголовок обмежує, які зовнішні ресурси сторінка може завантажувати та з якими може взаємодіяти.

До 31 жовтня 2026 року політика для безкоштовних акаунтів блокувала запити скриптів до даних з інших вебсайтів і блокувала надсилання форм на інші вебсайти. Віджети коментарів, які залежали від будь-якого з цих механізмів, не працювали на безкоштовних акаунтах.

З цієї дати безкоштовні акаунти використовують пом'якшену політику:

[inline-code-attrs-start title = 'Політика Content-Security-Policy Neocities для безкоштовних акаунтів'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
content-security-policy: upgrade-insecure-requests; default-src 'unsafe-inline' 'unsafe-eval' 'self' data: blob: *
[inline-code-end]

Код FastComments завантажує один скрипт з `cdn.fastcomments.com` та відображає розділ коментарів в iframe, що подається з `fastcomments.com`. Ця політика дозволяє обидва дії. План Supporter не потрібен, і жодних змін на сайті не потрібно.

Якщо розділ коментарів не з'являється, відкрийте консоль розробника браузера на сторінці та перевірте наявність повідомлень, що згадують `Content-Security-Policy`.
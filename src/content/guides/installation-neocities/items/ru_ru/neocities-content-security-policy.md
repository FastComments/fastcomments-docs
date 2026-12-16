Neocities отправляет заголовок `Content-Security-Policy` с каждой страницей. Этот заголовок ограничивает, какие внешние ресурсы страница может загружать и к каким обращаться.

До 31 октября 2026 года политика для бесплатных аккаунтов блокировала запросы скриптов к данным с других сайтов и блокировала отправку форм на другие сайты. Виджеты комментариев, зависящие от любой из этих возможностей, не работали на бесплатных аккаунтах.

С этой даты бесплатные аккаунты используют более мягкую политику:

[inline-code-attrs-start title = 'Политика Content-Security-Policy Neocities для бесплатных аккаунтов'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
content-security-policy: upgrade-insecure-requests; default-src 'unsafe-inline' 'unsafe-eval' 'self' data: blob: *
[inline-code-end]

Код FastComments загружает один скрипт с `cdn.fastcomments.com` и отображает раздел комментариев в iframe, обслуживаемом с `fastcomments.com`. Эта политика разрешает и то, и другое. План Supporter не требуется, и изменения на сайте не нужны.

Если раздел комментариев не появляется, откройте консоль разработчика браузера на странице и проверьте сообщения, упоминающие `Content-Security-Policy`.
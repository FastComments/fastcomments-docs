Neocities изпраща `Content-Security-Policy` хедър с всяка страница. Хедърът ограничава кои външни ресурси може да зарежда и с кого може да контактува една страница.

До 31 октомври 2026 г. политиката за безплатните акаунти блокираше скриптовете от заявяване на данни от други уебсайтове и блокираше формите от изпращане към други уебсайтове. Уиджетите за коментари, които разчитат на някое от тези, не работеха на безплатните акаунти.

От тази дата безплатните акаунти използват по-облекчена политика:

[inline-code-attrs-start title = 'Neocities Content-Security-Policy за безплатни акаунти'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
content-security-policy: upgrade-insecure-requests; default-src 'unsafe-inline' 'unsafe-eval' 'self' data: blob: *
[inline-code-end]

Кодът на FastComments зарежда един скрипт от `cdn.fastcomments.com` и визуализира секцията за коментари в iframe, сервиран от `fastcomments.com`. Тази политика позволява и двете. Не е необходим Supporter план и не се изисква промяна по сайта.

Ако секцията за коментари не се появи, отворете конзолата за разработчици в браузъра на страницата и проверете за съобщения, които споменават `Content-Security-Policy`.
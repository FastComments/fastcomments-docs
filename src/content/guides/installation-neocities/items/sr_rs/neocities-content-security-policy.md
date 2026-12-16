Neocities шаље `Content-Security-Policy` заглавље са сваком страницом. Ово заглавље ограничава које спољне ресурсе страница може да учитава и са којима може да комуницира.

До 31. октобра 2026. политика за бесплатне налоге је блокирала скрипте да захтевају податке са других веб-сајтова и блокирала обрасце да шаљу податке другим веб-сајтовима. Видџети за коментаре који зависе од било чега од овога нису радили на бесплатним налозима.

Од тог датума, бесплатни налози користе опуштенију политику:

[inline-code-attrs-start title = 'Neocities Content-Security-Policy за бесплатне налоге'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
content-security-policy: upgrade-insecure-requests; default-src 'unsafe-inline' 'unsafe-eval' 'self' data: blob: *
[inline-code-end]

FastComments код учитава једну скрипту са `cdn.fastcomments.com` и приказује секцију за коментаре у iframe-у који се сервира са `fastcomments.com`. Ова политика дозвољава обоје. Није потребан Supporter план нити било каква измена сајта.

Ако се секција за коментаре не појављује, отворите конзолу за програмере у прегледачу на страници и проверите да ли постоје поруке које помињу `Content-Security-Policy`.
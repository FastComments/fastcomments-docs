Neocities stuurt bij elke pagina een `Content-Security-Policy` header mee. Deze header beperkt welke externe bronnen een pagina kan laden en benaderen.

Tot 31 oktober 2026 blokkeerde het beleid voor gratis accounts dat scripts gegevens van andere websites konden opvragen en dat formulieren naar andere websites konden verzenden. Comment-widgets die van een van deze twee afhankelijk waren, werkten niet op gratis accounts.

Sinds die datum gebruiken gratis accounts een soepeler beleid:

[inline-code-attrs-start title = 'Neocities Content-Security-Policy voor gratis accounts'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
content-security-policy: upgrade-insecure-requests; default-src 'unsafe-inline' 'unsafe-eval' 'self' data: blob: *
[inline-code-end]

De FastComments code laadt één script van `cdn.fastcomments.com` en rendert het commentaargedeelte in een iframe dat wordt aangeboden vanaf `fastcomments.com`. Dit beleid staat beide toe. Er is geen Supporter-abonnement en geen wijziging aan de site nodig.

Als het commentaargedeelte niet verschijnt, open dan de browser developer console op de pagina en controleer op berichten die `Content-Security-Policy` vermelden.
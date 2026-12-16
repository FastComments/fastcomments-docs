Neocities invia un header `Content-Security-Policy` con ogni pagina. L'header limita quali risorse esterne una pagina può caricare e contattare.

Fino al 31 ottobre 2026, la policy per gli account gratuiti bloccava gli script dal richiedere dati ad altri siti web e bloccava i moduli dall'invio ad altri siti web. I widget dei commenti che dipendevano da una di queste funzionalità non funzionavano sugli account gratuiti.

Da quella data, gli account gratuiti utilizzano una policy più permissiva:

[inline-code-attrs-start title = 'Content-Security-Policy di Neocities per gli account gratuiti'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
content-security-policy: upgrade-insecure-requests; default-src 'unsafe-inline' 'unsafe-eval' 'self' data: blob: *
[inline-code-end]

Il codice di FastComments carica uno script da `cdn.fastcomments.com` e visualizza la sezione dei commenti in un iframe servito da `fastcomments.com`. Questa policy consente entrambe le operazioni. Non è necessario il piano Supporter né alcuna modifica al sito.

Se la sezione dei commenti non appare, apri la console degli sviluppatori del browser sulla pagina e verifica la presenza di messaggi che menzionano `Content-Security-Policy`.
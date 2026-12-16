Neocities sender en `Content-Security-Policy`-header med hver side. Headeren begrænser, hvilke eksterne ressourcer en side kan indlæse og kontakte.

Indtil den 31. oktober 2026 blokerede politikken for gratis konti scripts i at anmode om data fra andre websteder og blokerede formularer i at sende til andre websteder. Comment-widgets, der var afhængige af en af disse, virkede ikke på gratis konti.

Siden den dato bruger gratis konti en afslappet politik:

[inline-code-attrs-start title = 'Neocities Content-Security-Policy for gratis konti'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
content-security-policy: upgrade-insecure-requests; default-src 'unsafe-inline' 'unsafe-eval' 'self' data: blob: *
[inline-code-end]

FastComments-koden indlæser ét script fra `cdn.fastcomments.com` og renderer kommentarsektionen i en iframe, der serveres fra `fastcomments.com`. Denne politik tillader begge dele. Ingen Supporter-plan og ingen ændring af webstedet er påkrævet.

Hvis kommentarsektionen ikke vises, skal du åbne browserens udviklerkonsol på siden og tjekke for beskeder, der nævner `Content-Security-Policy`.
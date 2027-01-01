Document360 har en valgfri Content Security Policy (CSP)-indstilling, der begrænser, hvilke eksterne ressider kundebasewebstedet kan indlæse. Hvis den er aktiveret, skal du tilføje FastComments-domænerne til politikken. Hvis den ikke er aktiveret, kræves ingen ændring.

1. I Knowledge base-portalen skal du gå til `Settings` > `Knowledge base site` > `Security`.
2. Tilføj `https://cdn.fastcomments.com` i feltet `Script source`.
3. Tilføj `https://fastcomments.com` i feltet `Frame source`.
4. Klik på `Save`.

Adskil flere domæner i et felt med kommaer.

For FastComments-konti i EU-regionen skal du i stedet bruge `https://cdn-eu.fastcomments.com` og `https://eu.fastcomments.com`.

Hvis widgetten ikke vises, skal du åbne browserens udviklerkonsol på en artikelside og se efter meddelelser, der nævner `Content-Security-Policy`.
Koden sætter `urlId`, som identificerer kommentartråden, til artiklens sti. For eksempel har artiklen på `https://docs.example.com/docs/set-up-billing` `urlId` `/docs/set-up-billing`. Query-parametre, URL-hashen og domænet er ikke en del af værdien.

- Ændring af en artikels slug ændrer dens sti, og artiklen viser derefter en ny, tom tråd. En redirect-regel i Document360 flytter ikke kommentarerne. Ændring af kun titlen ændrer ikke slugen.
- En artikel i standardsproget kan være tilgængelig både med og uden sprogkoden i URL'en, såsom `/docs/en/set-up-billing` og `/docs/set-up-billing`. Koden fjerner standardsprogkoden fra stien, så begge URL'er viser samme tråd.
- Oversættelser på andre sprog beholder deres sprogkode i stien, så hver oversættelse har sin egen tråd.

Ændring af `DEFAULT_LANGUAGE` efter at der er blevet efterladt kommentarer ændrer `urlId` for nogle artikler, som derefter viser en anden tråd.

Se [urlId-dokumentationen](/guide-customizations-and-configuration.html#url-id) for mere information.
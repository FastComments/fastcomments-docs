Indsæt følgende kode i embed-kodeboksen, og klik derefter på **Næste** og **Indsæt**.

[code-example-start config = {url: 'https://sites.google.com/view/your-site/about', urlId: 'about-page'}; linesToHighlight = [6, 7]; title = 'Google Sites FastComments-kode'; code-example-end]

Ændre de to fremhævede værdier for hver side:

- `urlId` identificerer kommentartråden. Brug en anden værdi på hver side, f.eks. `'about-page'` eller `'contact-page'`. Sider, der bruger samme `urlId`, viser samme tråd.
- `url` er den offentliggjorte adresse på siden. Den bruges til links til siden, f.eks. i notifikations-e-mails.

Google Sites kører embed-kode i en separat ramme, der serveres fra et Google-domæne, ikke på din sides adresse. Uden `urlId` bruger widget'en adressen på den ramme, som ændrer sig mellem sideindlæsninger, så tråden ville ikke blive fundet igen. Sæt `urlId` i hver embed.
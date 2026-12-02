Plak de volgende code in het embed-codevak en klik vervolgens op **Next** en **Insert**.

[code-example-start config = {url: 'https://sites.google.com/view/your-site/about', urlId: 'about-page'}; linesToHighlight = [6, 7]; title = 'Google Sites FastComments Code'; code-example-end]

Wijzig de twee gemarkeerde waarden voor elke pagina:

- `urlId` identificeert de commentaardraad. Gebruik op elke pagina een andere waarde, bijvoorbeeld `'about-page'` of `'contact-page'`. Pagina's die dezelfde `urlId` gebruiken, tonen dezelfde draad.
- `url` is het gepubliceerde adres van de pagina. Het wordt gebruikt voor links naar de pagina, bijvoorbeeld in notificatie-e-mails.

Google Sites voert embed-code uit in een apart frame dat wordt aangeboden vanaf een Google-domein, niet op het pagina-adres van uw site. Zonder `urlId` gebruikt de widget het adres van dat frame, dat wisselt tussen paginaladingen, waardoor de draad niet meer gevonden zou worden. Stel `urlId` in bij elke embed.
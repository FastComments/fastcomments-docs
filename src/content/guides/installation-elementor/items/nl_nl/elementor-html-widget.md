De HTML-widget van Elementor accepteert HTML, CSS en JavaScript, en is inbegrepen bij de gratis Elementor-plugin ([HTML widget](https://elementor.com/help/html-widget/)). Gebruik deze om reacties toe te voegen aan een individuele pagina, zoals een landingspagina, zonder de FastComments-plugin.

Standaard kunnen alleen beheerders de HTML-widget gebruiken. Dit kan worden gewijzigd in de Role Manager van Elementor.

1. Open de pagina in de Elementor-editor.
2. Sleep de `HTML`-widget van het widgetpaneel naar de positie waar de reacties moeten verschijnen.
3. Plak de volgende code in het veld `HTML Code`:

[code-example-start config = {}; title = 'FastComments Elementor Code'; code-example-end]

Publiceer de pagina, of werk deze bij als deze al gepubliceerd is.

Als je bent ingelogd bij FastComments, bevat de bovenstaande snippet je tenant-ID. Als de tenant-ID in de snippet `demo` is, log dan in en herlaad deze pagina, of vervang `demo` door [je tenant-ID](https://fastcomments.com/auth/my-account/get-acct-code).

#### Reactiethreads

De snippet identificeert de reactiethread aan de hand van de pagina-URL, dus dezelfde code kan op meerdere pagina's worden geplakt en elke pagina heeft zijn eigen thread. Om de thread te behouden wanneer de URL verandert, stel je een [URL ID](/guide-customizations-and-configuration.html#url-id) in de configuratie in, met een andere waarde op elke pagina.

#### Gebruik één methode per pagina

De HTML-widget verwijdert het WordPress-reactiegedeelte niet. Als de pagina ook het WordPress-reactiegedeelte toont, schakel dan `Allow Comments` uit in de pagina-instellingen.

Voeg de snippet niet toe aan berichten die reacties tonen via de FastComments-plugin. De plugin identificeert threads aan de hand van het WordPress-bericht-ID en de snippet aan de hand van de pagina-URL, dus de twee zouden verschillende threads tonen. De geplande synchronisatie van de plugin kopieert geen reacties die via de snippet zijn geplaatst naar de WordPress-database.
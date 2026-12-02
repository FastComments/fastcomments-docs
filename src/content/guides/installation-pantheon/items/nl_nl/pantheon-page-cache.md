De Global CDN van Pantheon cachet volledige pagina's. FastComments werkt ermee zonder cache-regels of uitsluitingen, op zowel WordPress als Drupal.

#### Anonieme bezoekers

De WordPress-plugin en de Drupal-module genereren een container-element en een script dat laadt vanaf `cdn.fastcomments.com` en `FastCommentsUI` aanroept. Reacties worden geladen in de browser van de bezoeker en niet in de HTML gerenderd. De widgetconfiguratie op de pagina is hetzelfde voor elke anonieme bezoeker van een pagina, dus gecachte pagina's zijn correct voor alle anonieme bezoekers, en nieuwe reacties verschijnen zonder de cache te legen.

De Drupal-module voegt ook de `user` cache-context en de `config:fastcomments.settings` cache-tag toe aan zijn output, zodat Drupal's eigen render cache de widget per gebruiker varieert en deze ongeldig maakt wanneer de module-instellingen worden opgeslagen.

#### Ingelogde gebruikers en SSO

Met SSO ingeschakeld bevat de pagina-HTML de SSO-payload van de ingelogde gebruiker. De Global CDN cachet geen verzoeken die een sessiecookie bevatten. Pantheon's lijst met cache-busting cookie-patronen omvat ([Pantheon Docs: Working with Cookies](https://docs.pantheon.io/cookies)):

- `S+ESS[a-z0-9]+`, wat overeenkomt met Drupal's `SESS`- en `SSESS`-sessiecookies.
- `wordpress[A-Za-z0-9_]*`, wat overeenkomt met WordPress's `wordpress_logged_in_`-cookie.

Verzoeken van ingelogde gebruikers omzeilen de cache, dus een SSO-payload wordt nooit opgeslagen in een gecachte pagina of aan een andere bezoeker getoond. De cookielijst wordt door Pantheon voor het hele platform ingesteld en kan niet per site worden gewijzigd.

#### De cache legen

Maak de cache van een omgeving leeg na het inschakelen, configureren of verwijderen van FastComments erop:

- Open in het Site Dashboard de omgeving en klik op `Clear Caches`. Dit maakt de caches van de omgeving en de Global CDN leeg.
- Met Terminus:

[inline-code-attrs-start title = 'Maak de Live-cache leeg'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus env:clear-cache <site>.live
[inline-code-end]

Bij het deployen naar Live vanuit het dashboard maakt de optie `Clear Caches` de cache leeg als onderdeel van de deploy. Widgetaanpassingen die in het FastComments-dashboard worden gedaan, vereisen geen cache-leegmaak, omdat de widget deze in de browser laadt.
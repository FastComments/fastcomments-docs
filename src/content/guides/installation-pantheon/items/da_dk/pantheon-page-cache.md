Pantheons Global CDN cacher hele sider. FastComments fungerer med den uden cache-regler eller eksklusioner, både på WordPress og Drupal.

#### Anonyme besøgende

WordPress-pluginet og Drupal-modulet udsender et container-element og et script, der indlæses fra `cdn.fastcomments.com` og kalder `FastCommentsUI`. Kommentarer indlæses i den besøgendes browser og renderes ikke ind i HTML'en. Widget-konfigurationen på siden er den samme for alle anonyme besøgende på en side, så cachelagrede sider er korrekte for alle anonyme besøgende, og nye kommentarer vises uden at rydde cachen.

Drupal-modulet tilføjer også `user` cache-konteksten og `config:fastcomments.settings` cache-tagget til sit output, så Drupals egen render-cache varierer widgeten pr. bruger og invaliderer den, når modulindstillingerne gemmes.

#### Loggede brugere og SSO

Med SSO aktiveret indeholder sidens HTML SSO-payloaden for den loggede bruger. Global CDN cacher ikke anmodninger, der indeholder en session-cookie. Pantheons liste over cache-busting cookie-mønstre inkluderer ([Pantheon Docs: Working with Cookies](https://docs.pantheon.io/cookies)):

- `S+ESS[a-z0-9]+`, som matcher Drupals `SESS`- og `SSESS`-session-cookies.
- `wordpress[A-Za-z0-9_]*`, som matcher WordPress' `wordpress_logged_in_`-cookie.

Anmodninger fra loggede brugere omgår cachen, så en SSO-payload gemmes aldrig i en cachet side eller serveres til en anden besøgende. Cookielisten fastsættes af Pantheon for hele platformen og kan ikke ændres pr. site.

#### Rydning af cachen

Ryd cachen for et miljø efter aktivering, konfiguration eller fjernelse af FastComments på det:

- I Site Dashboard skal du åbne miljøet og klikke på `Clear Caches`. Dette rydder miljøets caches og Global CDN.
- Med Terminus:

[inline-code-attrs-start title = 'Ryd live-cachen'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus env:clear-cache <site>.live
[inline-code-end]

Ved udrulning til Live fra dashboardet rydder `Clear Caches`-indstillingen cachen som en del af udrulningen. Widget-tilpasninger foretaget i FastComments-dashboardet kræver ikke rydning af cachen, da widgeten indlæser dem i browseren.
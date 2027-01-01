Wagtail bevat een opmerkingenfunctie in de pagina-editor. Redacteuren gebruiken deze om notities te plaatsen op velden van een pagina en om op elkaar te reageren in de admin. Deze opmerkingen worden niet getoond aan bezoekers van de site en hebben geen relatie met FastComments. Beide kunnen op dezelfde site worden gebruikt.

Admin-opmerkingen zijn standaard ingeschakeld. Ze worden beheerd via een Django-instelling:

[inline-code-attrs-start title = 'Wagtail Admin-opmerkingen Uitschakelen'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
WAGTAILADMIN_COMMENTS_ENABLED = False
[inline-code-end]

Deze instelling heeft geen effect op de FastComments-widget. FastComments-opmerkingen worden gemodereerd in je [FastComments account](https://fastcomments.com/auth/my-account), niet in de Wagtail admin.
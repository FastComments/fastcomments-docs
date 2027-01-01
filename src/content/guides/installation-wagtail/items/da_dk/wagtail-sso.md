Med Secure SSO kommenterer besøgende, der er logget ind på din Django-side, med deres konto på siden. [FastComments Django-pakken](/guide-lib-django.html) opretter de signerede SSO-data på serveren og outputter widgetten med et template-tag.

Pakken understøtter Django 4.2, 5.0, 5.1 og 5.2 og kræver Python 3.10 eller nyere. Wagtail 8.1 understøtter Django 5.2, 6.0 og 6.1, så med Wagtail 8.1 gælder pakken for projekter, der bruger Django 5.2. På andre Django-versioner skal du generere SSO-dataene i din egen serverkode som beskrevet i [Secure SSO-dokumentationen](/guide-customizations-and-configuration.html#sso-secure).

#### Brug pakken i kommentarskabelonen

Installér pakken og tilføj `fastcomments_django` til `INSTALLED_APPS` som beskrevet i [pakkedokumentationen](/guide-lib-django.html). Tilføj derefter konfigurationen til din settings-fil:

[inline-code-attrs-start title = 'FastComments-indstillinger'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import os

FASTCOMMENTS = {
    "TENANT_ID": os.environ["FASTCOMMENTS_TENANT_ID"],
    "API_KEY": os.environ["FASTCOMMENTS_API_KEY"],
    "SSO": {
        "ENABLED": True,
        "MODE": "secure",
    },
}
[inline-code-end]

`API_KEY` er din [FastComments API-hemmelighed](https://fastcomments.com/auth/my-account/api-secret). Output den ikke i en skabelon eller i JavaScript.

Erstat indholdet af `includes/fastcomments.html` med template-tagget:

[inline-code-attrs-start title = 'includes/fastcomments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtailcore_tags fastcomments %}
{% if not request.is_preview %}
    {% fullpageurl page as page_url %}
    {% fastcomments url_id=page.pk|stringformat:"s" url=page_url pageTitle=page.title %}
{% endif %}
[inline-code-end]

Widgettens login- og logout-links bruger Django-URL-mønstrene med navnene `login` og `logout`. Hvis dit projekt bruger andre URL'er, skal du sætte `LOGIN_URL` og `LOGOUT_URL` i `SSO`-indstillingerne.

Tagget læser den loggede bruger fra requesten. Wagtail-administratorkonti er Django-brugere, så en redaktør, der er logget ind i admin, kommenterer også med den konto på den offentlige side.

Som standard bruger pakken Django-brugerens primærnøgle som FastComments-bruger-ID. Pakkedokumentationen beskriver, hvordan man mapper ID, navn og avatar til andre felter. Vælg ID'et før lancering, da en senere ændring adskiller brugerne fra deres eksisterende kommentarer.

Outputtet fra denne skabelon indeholder data for den loggede bruger. Placér den ikke inde i et cached skabelonfragment, og server den ikke fra en sidecache, der deles mellem brugere.
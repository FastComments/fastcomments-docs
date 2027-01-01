Met Secure SSO reageren bezoekers die zijn ingelogd op je Django-site met hun site-account. Het [FastComments Django package](/guide-lib-django.html) maakt de ondertekende SSO-data op de server en rendert de widget met een template tag.

Het package ondersteunt Django 4.2, 5.0, 5.1 en 5.2, en vereist Python 3.10 of hoger. Wagtail 8.1 ondersteunt Django 5.2, 6.0 en 6.1, dus met Wagtail 8.1 is het package van toepassing op projecten die Django 5.2 gebruiken. Op andere Django-versies genereer je de SSO-data in je eigen servercode zoals beschreven in de [Secure SSO documentatie](/guide-customizations-and-configuration.html#sso-secure).

#### Gebruik het Package in het Comments Template

Installeer het package en voeg `fastcomments_django` toe aan `INSTALLED_APPS` zoals beschreven in de [package documentatie](/guide-lib-django.html). Voeg daarna de configuratie toe aan je settings-bestand:

[inline-code-attrs-start title = 'FastComments Settings'; type = 'python'; isFunctional = false; inline-code-attrs-end]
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

`API_KEY` is je [FastComments API secret](https://fastcomments.com/auth/my-account/api-secret). Voeg dit niet uit in een template of in JavaScript.

Vervang de inhoud van `includes/fastcomments.html` door de template tag:

[inline-code-attrs-start title = 'includes/fastcomments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtailcore_tags fastcomments %}
{% if not request.is_preview %}
    {% fullpageurl page as page_url %}
    {% fastcomments url_id=page.pk|stringformat:"s" url=page_url pageTitle=page.title %}
{% endif %}
[inline-code-end]

De login- en logout-links van de widget gebruiken de Django URL patterns genaamd `login` en `logout`. Als je project andere URL's gebruikt, stel dan `LOGIN_URL` en `LOGOUT_URL` in bij de `SSO` settings.

De tag leest de ingelogde gebruiker uit de request. Wagtail admin-accounts zijn Django-gebruikers, dus een redacteur die is ingelogd op de admin reageert op de publieke site ook met dat account.

Standaard gebruikt het package de primary key van de Django-gebruiker als FastComments user ID. De package documentatie beschrijft hoe je het ID, de naam en de avatar aan andere velden kunt koppelen. Kies het ID vóór de lancering, want het later wijzigen scheidt gebruikers van hun bestaande reacties.

De output van dit template bevat data voor de ingelogde gebruiker. Plaats het niet binnen een gecachet template fragment en serveer het niet vanuit een page cache die tussen gebruikers wordt gedeeld.
Z Secure SSO se obiskovalci, ki so prijavljeni na vaše spletno mesto Django, komentirajo s svojim računom na spletnem mestu. [Paket FastComments za Django](/guide-lib-django.html) ustvari podpisane SSO podatke na strežniku in izpiše pripomoček s pomočjo predložne oznake.

Paket podpira Django 4.2, 5.0, 5.1 in 5.2 ter zahteva Python 3.10 ali novejšega. Wagtail 8.1 podpira Django 5.2, 6.0 in 6.1, zato se pri Wagtail 8.1 paket nanaša na projekte, ki uporabljajo Django 5.2. Na drugih različicah Django ustvarite SSO podatke v lastni kodi strežnika, kot je opisano v [dokumentaciji Secure SSO](/guide-customizations-and-configuration.html#sso-secure).

#### Uporaba paketa v predlogi za komentarje

Namestite paket in dodajte `fastcomments_django` v `INSTALLED_APPS`, kot je opisano v [dokumentaciji paketa](/guide-lib-django.html). Nato dodajte konfiguracijo v svojo datoteko nastavitev:

[inline-code-attrs-start title = 'Nastavitve FastComments'; type = 'python'; isFunctional = false; inline-code-attrs-end]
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

`API_KEY` je vaš [API skrivni ključ FastComments](https://fastcomments.com/auth/my-account/api-secret). Ne izpisujte ga v predlogi ali v JavaScriptu.

Zamenjajte vsebino `includes/fastcomments.html` s predložno oznako:

[inline-code-attrs-start title = 'includes/fastcomments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtailcore_tags fastcomments %}
{% if not request.is_preview %}
    {% fullpageurl page as page_url %}
    {% fastcomments url_id=page.pk|stringformat:"s" url=page_url pageTitle=page.title %}
{% endif %}
[inline-code-end]

Povezavi za prijavo in odjavo pripomočka uporabljata Django URL vzorca z imenoma `login` in `logout`. Če vaš projekt uporablja druge URL-je, nastavite `LOGIN_URL` in `LOGOUT_URL` v nastavitvah `SSO`.

Oznaka prebere prijavljenega uporabnika iz zahteve. Administratorski računi Wagtail so uporabniki Django, zato urednik, ki je prijavljen v administracijo, komentira na javnem spletnem mestu s tem računom.

Privzeto paket uporablja primarni ključ uporabnika Django kot uporabniški ID FastComments. Dokumentacija paketa opisuje, kako preslikati ID, ime in avatar na druga polja. Izberite ID pred izidom, ker ga pozneje sprememba loči uporabnike od njihovih obstoječih komentarjev.

Izhod te predloge vsebuje podatke prijavljenega uporabnika. Ne postavljajte ga v predpomnjen del predloge ali ga strežite iz predpomnilnika strani, ki je v skupni rabi med uporabniki.
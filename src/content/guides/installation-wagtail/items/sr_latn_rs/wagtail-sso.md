Uz Secure SSO, posetioci koji su prijavljeni na vaš Django sajt komentarišu sa svojim sajtnim nalogom. [FastComments Django paket](/guide-lib-django.html) kreira potpisane SSO podatke na serveru i prikazuje vidžet pomoću template taga.

Paket podržava Django 4.2, 5.0, 5.1 i 5.2, i zahteva Python 3.10 ili noviji. Wagtail 8.1 podržava Django 5.2, 6.0 i 6.1, tako da sa Wagtail 8.1 paket važi za projekte koji koriste Django 5.2. Na drugim Django verzijama, generišite SSO podatke u svom sopstvenom server kodu kako je opisano u [Secure SSO dokumentaciji](/guide-customizations-and-configuration.html#sso-secure).

#### Korišćenje paketa u Comments template-u

Instalirajte paket i dodajte `fastcomments_django` u `INSTALLED_APPS` kako je opisano u [dokumentaciji paketa](/guide-lib-django.html). Zatim dodajte konfiguraciju u svoj settings fajl:

[inline-code-attrs-start title = 'FastComments podešavanja'; type = 'python'; isFunctional = false; inline-code-attrs-end]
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

`API_KEY` je vaš [FastComments API secret](https://fastcomments.com/auth/my-account/api-secret). Ne prikazujte ga u template-u ili u JavaScript-u.

Zamenite sadržaj `includes/fastcomments.html` template tagom:

[inline-code-attrs-start title = 'includes/fastcomments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtailcore_tags fastcomments %}
{% if not request.is_preview %}
    {% fullpageurl page as page_url %}
    {% fastcomments url_id=page.pk|stringformat:"s" url=page_url pageTitle=page.title %}
{% endif %}
[inline-code-end]

Linkovi za prijavu i odjavu vidžeta koriste Django URL obrasce nazvane `login` i `logout`. Ako vaš projekat koristi druge URL-ove, postavite `LOGIN_URL` i `LOGOUT_URL` u `SSO` podešavanjima.

Tag čita prijavljenog korisnika iz request-a. Wagtail admin nalozi su Django korisnici, tako da urednik koji je prijavljen u admin deo komentariše i sa tim nalogom na javnom sajtu.

Po podrazumevanju, paket koristi primarni ključ Django korisnika kao FastComments korisnički ID. Dokumentacija paketa opisuje kako da mapirate ID, ime i avatar na druga polja. Izaberite ID pre lansiranja, jer njegova kasnija promena odvaja korisnike od njihovih postojećih komentara.

Ispis ovog template-a sadrži podatke za prijavljenog korisnika. Ne stavljajte ga u keširani template fragment i ne serviraćete ga iz keša stranice koji je deljen između korisnika.
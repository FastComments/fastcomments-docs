Uz Secure SSO, posjetitelji koji su prijavljeni na vašu Django stranicu komentiraju sa svojim računom na toj stranici. [FastComments Django paket](/guide-lib-django.html) kreira potpisane SSO podatke na serveru i prikazuje widget pomoću template taga.

Paket podržava Django 4.2, 5.0, 5.1 i 5.2 te zahtijeva Python 3.10 ili noviji. Wagtail 8.1 podržava Django 5.2, 6.0 i 6.1, pa uz Wagtail 8.1 paket vrijedi za projekte koji koriste Django 5.2. Na drugim verzijama Djangoa generirajte SSO podatke u vlastitom server kodu kako je opisano u [Secure SSO dokumentaciji](/guide-customizations-and-configuration.html#sso-secure).

#### Korištenje paketa u predlošku za komentare

Instalirajte paket i dodajte `fastcomments_django` u `INSTALLED_APPS` kako je opisano u [dokumentaciji paketa](/guide-lib-django.html). Zatim dodajte konfiguraciju u svoju datoteku postavki:

[inline-code-attrs-start title = 'FastComments postavke'; type = 'python'; isFunctional = false; inline-code-attrs-end]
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

`API_KEY` je vaša [FastComments API tajna](https://fastcomments.com/auth/my-account/api-secret). Ne prikazujte je u predlošku ni u JavaScriptu.

Zamijenite sadržaj datoteke `includes/fastcomments.html` template tagom:

[inline-code-attrs-start title = 'includes/fastcomments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtailcore_tags fastcomments %}
{% if not request.is_preview %}
    {% fullpageurl page as page_url %}
    {% fastcomments url_id=page.pk|stringformat:"s" url=page_url pageTitle=page.title %}
{% endif %}
[inline-code-end]

Linkovi za prijavu i odjavu widgeta koriste Django URL obrasce nazvane `login` i `logout`. Ako vaš projekt koristi druge URL-ove, postavite `LOGIN_URL` i `LOGOUT_URL` u `SSO` postavkama.

Tag čita prijavljenog korisnika iz zahtjeva. Wagtail admin računi su Django korisnici, pa urednik koji je prijavljen u admin sučelje komentira i s tim računom na javnoj stranici.

Prema zadanim postavkama, paket koristi primarni ključ Django korisnika kao FastComments korisnički ID. Dokumentacija paketa opisuje kako mapirati ID, ime i avatar na druga polja. Odaberite ID prije lansiranja, jer njegova kasnija promjena odvaja korisnike od njihovih postojećih komentara.

Ispis ovog predloška sadrži podatke za prijavljenog korisnika. Ne stavljajte ga u predmemorirani dio predloška niti ga poslužujte iz predmemorije stranice koja je dijeljena između korisnika.
Dzięki Secure SSO odwiedzający zalogowani na Twojej stronie Django komentują przy użyciu konta ze swojej witryny. [Pakiet FastComments Django](/guide-lib-django.html) tworzy podpisane dane SSO na serwerze i wyświetla widżet za pomocą tagu szablonu.

Pakiet obsługuje Django 4.2, 5.0, 5.1 i 5.2 oraz wymaga Pythona 3.10 lub nowszego. Wagtail 8.1 obsługuje Django 5.2, 6.0 i 6.1, więc przy Wagtail 8.1 pakiet dotyczy projektów korzystających z Django 5.2. Na innych wersjach Django wygeneruj dane SSO we własnym kodzie serwera, zgodnie z opisem w [dokumentacji Secure SSO](/guide-customizations-and-configuration.html#sso-secure).

#### Użycie pakietu w szablonie komentarzy

Zainstaluj pakiet i dodaj `fastcomments_django` do `INSTALLED_APPS`, zgodnie z opisem w [dokumentacji pakietu](/guide-lib-django.html). Następnie dodaj konfigurację do pliku ustawień:

[inline-code-attrs-start title = 'Ustawienia FastComments'; type = 'python'; isFunctional = false; inline-code-attrs-end]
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

`API_KEY` to Twój [sekret API FastComments](https://fastcomments.com/auth/my-account/api-secret). Nie wyświetlaj go w szablonie ani w JavaScript.

Zastąp zawartość `includes/fastcomments.html` tagiem szablonu:

[inline-code-attrs-start title = 'includes/fastcomments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtailcore_tags fastcomments %}
{% if not request.is_preview %}
    {% fullpageurl page as page_url %}
    {% fastcomments url_id=page.pk|stringformat:"s" url=page_url pageTitle=page.title %}
{% endif %}
[inline-code-end]

Linki logowania i wylogowania widżetu używają wzorców URL Django o nazwach `login` i `logout`. Jeśli Twój projekt używa innych adresów URL, ustaw `LOGIN_URL` i `LOGOUT_URL` w ustawieniach `SSO`.

Tag odczytuje zalogowanego użytkownika z żądania. Konta administratora Wagtail to użytkownicy Django, więc redaktor zalogowany do panelu administracyjnego komentuje również na stronie publicznej przy użyciu tego konta.

Domyślnie pakiet używa klucza głównego użytkownika Django jako identyfikatora użytkownika FastComments. Dokumentacja pakietu opisuje, jak mapować identyfikator, nazwę i avatar na inne pola. Wybierz identyfikator przed uruchomieniem, ponieważ jego późniejsza zmiana oddzieli użytkowników od ich istniejących komentarzy.

Wynik tego szablonu zawiera dane zalogowanego użytkownika. Nie umieszczaj go w buforowanym fragmencie szablonu ani nie serwuj go z pamięci podręcznej strony współdzielonej między użytkownikami.
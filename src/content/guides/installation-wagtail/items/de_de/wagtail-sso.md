Mit Secure SSO kommentieren Besucher, die auf Ihrer Django-Website angemeldet sind, mit ihrem Website-Konto. Das [FastComments Django-Paket](/guide-lib-django.html) erzeugt die signierten SSO-Daten auf dem Server und gibt das Widget über ein Template-Tag aus.

Das Paket unterstützt Django 4.2, 5.0, 5.1 und 5.2 und benötigt Python 3.10 oder neuer. Wagtail 8.1 unterstützt Django 5.2, 6.0 und 6.1, daher gilt das Paket mit Wagtail 8.1 für Projekte, die Django 5.2 verwenden. Auf anderen Django-Versionen erzeugen Sie die SSO-Daten in Ihrem eigenen Server-Code, wie in der [Secure-SSO-Dokumentation](/guide-customizations-and-configuration.html#sso-secure) beschrieben.

#### Verwendung des Pakets im Kommentare-Template

Installieren Sie das Paket und fügen Sie `fastcomments_django` zu `INSTALLED_APPS` hinzu, wie in der [Paket-Dokumentation](/guide-lib-django.html) beschrieben. Fügen Sie dann die Konfiguration zu Ihrer Settings-Datei hinzu:

[inline-code-attrs-start title = 'FastComments-Einstellungen'; type = 'python'; isFunctional = false; inline-code-attrs-end]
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

`API_KEY` ist Ihr [FastComments API-Secret](https://fastcomments.com/auth/my-account/api-secret). Geben Sie es nicht in einem Template oder in JavaScript aus.

Ersetzen Sie den Inhalt von `includes/fastcomments.html` durch das Template-Tag:

[inline-code-attrs-start title = 'includes/fastcomments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtailcore_tags fastcomments %}
{% if not request.is_preview %}
    {% fullpageurl page as page_url %}
    {% fastcomments url_id=page.pk|stringformat:"s" url=page_url pageTitle=page.title %}
{% endif %}
[inline-code-end]

Die Login- und Logout-Links des Widgets verwenden die Django-URL-Patterns mit den Namen `login` und `logout`. Wenn Ihr Projekt andere URLs verwendet, setzen Sie `LOGIN_URL` und `LOGOUT_URL` in den `SSO`-Einstellungen.

Das Tag liest den angemeldeten Benutzer aus dem Request. Wagtail-Admin-Konten sind Django-Benutzer, daher kommentiert ein Redakteur, der im Admin angemeldet ist, auch auf der öffentlichen Website mit diesem Konto.

Standardmäßig verwendet das Paket den Primärschlüssel des Django-Benutzers als FastComments-Benutzer-ID. Die Paket-Dokumentation beschreibt, wie Sie ID, Name und Avatar auf andere Felder abbilden können. Wählen Sie die ID vor dem Launch, da eine spätere Änderung Benutzer von ihren vorhandenen Kommentaren trennt.

Die Ausgabe dieses Templates enthält Daten des angemeldeten Benutzers. Platzieren Sie sie nicht innerhalb eines gecachten Template-Fragments und liefern Sie sie nicht über einen Seitencache aus, der zwischen Benutzern geteilt wird.
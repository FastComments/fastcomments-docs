Con Secure SSO, i visitatori che hanno effettuato l'accesso al tuo sito Django commentano con il loro account del sito. Il [pacchetto Django di FastComments](/guide-lib-django.html) crea i dati SSO firmati sul server e genera il widget tramite un template tag.

Il pacchetto supporta Django 4.2, 5.0, 5.1 e 5.2, e richiede Python 3.10 o successivo. Wagtail 8.1 supporta Django 5.2, 6.0 e 6.1, quindi con Wagtail 8.1 il pacchetto si applica ai progetti che utilizzano Django 5.2. Su altre versioni di Django, genera i dati SSO nel tuo codice server come descritto nella [documentazione Secure SSO](/guide-customizations-and-configuration.html#sso-secure).

#### Usa il Pacchetto nel Template dei Commenti

Installa il pacchetto e aggiungi `fastcomments_django` a `INSTALLED_APPS` come descritto nella [documentazione del pacchetto](/guide-lib-django.html). Quindi aggiungi la configurazione al tuo file delle impostazioni:

[inline-code-attrs-start title = 'Impostazioni FastComments'; type = 'python'; isFunctional = false; inline-code-attrs-end]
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

`API_KEY` è il tuo [segreto API di FastComments](https://fastcomments.com/auth/my-account/api-secret). Non inserirlo in un template o in JavaScript.

Sostituisci il contenuto di `includes/fastcomments.html` con il template tag:

[inline-code-attrs-start title = 'includes/fastcomments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtailcore_tags fastcomments %}
{% if not request.is_preview %}
    {% fullpageurl page as page_url %}
    {% fastcomments url_id=page.pk|stringformat:"s" url=page_url pageTitle=page.title %}
{% endif %}
[inline-code-end]

I link di login e logout del widget utilizzano i pattern URL di Django denominati `login` e `logout`. Se il tuo progetto utilizza altri URL, imposta `LOGIN_URL` e `LOGOUT_URL` nelle impostazioni `SSO`.

Il tag legge l'utente connesso dalla richiesta. Gli account admin di Wagtail sono utenti Django, quindi un editor che ha effettuato l'accesso all'admin commenta anche con quell'account sul sito pubblico.

Per impostazione predefinita, il pacchetto utilizza la chiave primaria dell'utente Django come ID utente FastComments. La documentazione del pacchetto descrive come mappare ID, nome e avatar ad altri campi. Scegli l'ID prima del lancio, perché modificarlo in seguito separa gli utenti dai loro commenti esistenti.

L'output di questo template contiene i dati dell'utente connesso. Non inserirlo all'interno di un frammento di template memorizzato nella cache né servirlo da una cache di pagina condivisa tra gli utenti.
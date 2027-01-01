Erstellen Sie ein Template, das nur den Widget-Code enthält, damit mehrere Seitentypen es verwenden können. In einem mit `wagtail start mysite` erstellten Projekt befinden sich projektweite Templates in `mysite/templates/`. Erstellen Sie `mysite/templates/includes/fastcomments.html` mit folgendem Inhalt:

[inline-code-attrs-start title = 'includes/fastcomments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtailcore_tags %}
{% if not request.is_preview %}
    {% fullpageurl page as page_url %}
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: '{{ page.pk|stringformat:"s" }}',
            {% if page_url %}url: '{{ page_url|escapejs }}',{% endif %}
            pageTitle: '{{ page.title|escapejs }}'
        });
    </script>
{% endif %}
[inline-code-end]

Ersetzen Sie `demo` durch Ihre Tenant-ID, die im [Code-Snippet in Ihrem FastComments-Konto](https://fastcomments.com/auth/my-account/get-acct-code) angezeigt wird.

Wenn sich Ihr FastComments-Konto in der EU-Region befindet, laden Sie das Skript von `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` und fügen Sie `region: 'eu'` zum Konfigurationsobjekt hinzu.

#### Werte im Template

- `page.pk` ist die ID der Seite. Sie wird als [urlId](/guide-customizations-and-configuration.html#url-id) verwendet, die den Kommentar-Thread identifiziert. Der Thread bleibt an die Seite gebunden, wenn sich deren Slug ändert.
- `fullpageurl` gibt die absolute URL der Seite aus. FastComments verwendet sie in Benachrichtigungs-E-Mails und Moderations-Links.
- `page.title` wird mit dem Thread gespeichert, um es in Moderations-Tools zu verwenden.

Der Filter `stringformat:"s"` gibt die ID ohne Zahlenformatierung aus. Wenn Djangos Einstellung `USE_THOUSAND_SEPARATOR` aktiviert ist, kann `{{ page.pk }}` als `1,234` gerendert werden, was die Identität des Threads ändern würde. Der Filter `escapejs` maskiert Anführungszeichen und andere Zeichen, damit ein Titel oder eine URL den JavaScript-String nicht beschädigen kann.

#### Hostname der Website

Wagtail erstellt die absolute URL aus dem `Hostname` und `Port` des Site-Eintrags, der in der Wagtail-Verwaltung unter `Settings` → `Sites` bearbeitet wird. Ein neues Wagtail-Projekt hat einen Site-Eintrag mit dem Hostnamen `localhost`. Setzen Sie den Hostnamen auf Ihre Domain und den Port auf `443`, wenn die Website HTTPS verwendet. Bei jedem anderen Port generiert Wagtail URLs, die mit `http://` beginnen.

Wagtail gibt keine URL für eine Seite zurück, die zu keinem Site-Eintrag gehört. Das Template lässt in diesem Fall `url` weg.

#### Vorschauen

Wagtail setzt `request.is_preview` auf true, wenn ein Redakteur eine Seite in der Vorschau anzeigt, und das Template gibt das Widget in Vorschauen nicht aus. Eine neue, noch nicht gespeicherte Seite hat noch keine ID, daher hat ihre Vorschau keinen Thread zum Laden. Verwenden Sie die veröffentlichte Seite, um das Widget zu prüfen.
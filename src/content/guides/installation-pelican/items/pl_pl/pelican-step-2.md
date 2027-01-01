Skopiuj poniższy kod do `theme_overrides/article.html`:

[inline-code-attrs-start title = 'theme_overrides/article.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% extends "!theme/article.html" %}

{% block content %}
{{ super() }}
{% if article.status != "draft" and article.comments|default("true")|lower != "false" %}
<div id="fastcomments-widget" class="body"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: {{ article.slug|tojson }},
        {% if SITEURL.startswith("http") %}
        url: {{ (SITEURL ~ "/" ~ article.url)|tojson }},
        {% endif %}
        pageTitle: {{ article.title|striptags|tojson }}
    });
</script>
{% endif %}
{% endblock %}
[inline-code-end]

Zastąp `demo` swoim identyfikatorem tenant, który jest widoczny we [fragmencie kodu na Twoim koncie FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

Jeśli Twoje konto znajduje się w regionie UE, zmień adres skryptu na `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` i dodaj `region: 'eu'` do obiektu konfiguracji.

Szablon działa następująco:

- `{% extends "!theme/article.html" %}` rozszerza szablon artykułu aktywnego motywu. `{{ super() }}` wyświetla oryginalny artykuł motywu, a widżet jest umieszczany po nim.
- Warunek `{% if %}` pomija szkice oraz artykuły, w których [wyłączono komentarze](#pelican-disable-per-article).
- `urlId` identyfikuje wątek komentarzy artykułu. Jest ustawiany na slug artykułu. Zobacz [Slugi i tłumaczenia](#pelican-slugs-and-translations).
- `url` to pełny adres URL artykułu, którego FastComments używa dla linków w e-mailach powiadomień oraz na stronie moderacji. Jest dołączany tylko wtedy, gdy `SITEURL` jest pełnym adresem.
- Filtr `tojson` zwraca każdą wartość jako ujętą w cudzysłów i escapowaną wartość tekstową JavaScript, więc nie dodawaj wokół niej cudzysłowów.
- Klasa `body` nadaje widżetowi szerokość kolumny treści w motywie `notmyidea`.

#### Motywy o innej strukturze

Kod wymaga, aby plik `article.html` motywu definiował blok o nazwie `content`, tak jak dołączone motywy `notmyidea` i `simple`. Jeśli widżet się nie pojawia, otwórz plik `article.html` motywu i użyj nazwy bloku zawierającego artykuł.

Jeśli motyw nie ma własnego pliku `article.html`, Pelican używa pliku z motywu `simple`. W takim przypadku zmień pierwszą linię na `{% extends "!simple/article.html" %}`.
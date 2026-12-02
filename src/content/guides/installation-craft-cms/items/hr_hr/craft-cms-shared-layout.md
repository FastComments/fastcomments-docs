Kada nekoliko sekcija dijeli isti predložak rasporeda, widget se može dodati u raspored jednom umjesto u svaki predložak unosa. Raspored se također renderira i za predloške koji ne pripadaju unosu, pa kôd omotajte u provjeru za varijablu `entry`:

[inline-code-attrs-start title = 'Craft CMS isječak rasporeda'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if entry is defined %}
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: '{{ entry.id }}',
            url: '{{ entry.url|e('js') }}',
            pageTitle: '{{ entry.title|e('js') }}'
        });
    </script>
{% endif %}
[inline-code-end]

Craft pruža varijablu `entry` kada renderira zahtjev za URL-om unosa. To uključuje unose u pojedinačnim sekcijama, poput početne stranice izrađene kao single, pa ti prikazuju widget. Da biste ograničili komentare na određene sekcije, dodajte widget u predloške tih sekcija kako je opisano u [Dodavanje widgeta u predložak unosa](#craft-cms-add-widget) umjesto toga.

Predložak koji dodjeljuje vlastitu varijablu pod nazivom `entry` putem `{% set %}` također prolazi ovu provjeru.

Koristite ovu metodu ili metodu po sekciji, ali ne obje, kako se widget ne bi prikazao dvaput na istoj stranici.
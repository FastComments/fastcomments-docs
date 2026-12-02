Kada nekoliko sekcija deli isti šablon rasporeda, vidžet se može dodati u raspored jednom, umesto u svaki šablon unosa. Raspored se takođe renderuje i za šablone koji ne pripadaju unosu, pa kôd treba obmotati u proveru postojanja promenljive `entry`:

[inline-code-attrs-start title = 'Craft CMS isječak za raspored'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Craft obezbeđuje promenljivu `entry` kada renderuje zahtev za URL unosa. To uključuje unose u pojedinačnim sekcijama, kao što je početna stranica napravljena kao single, pa te stranice takođe prikazuju vidžet. Da biste ograničili komentare na određene sekcije, dodajte vidžet u šablone tih sekcija kako je opisano u [Dodavanje vidžeta u šablon unosa](#craft-cms-add-widget) umesto toga.

Šablon koji dodeljuje sopstvenu promenljivu pod nazivom `entry` pomoću `{% set %}` takođe prolazi ovu proveru.

Koristite ili ovu metodu ili metodu po sekciji, ne obe, kako vidžet ne bi bio prikazan dva puta na istoj stranici.
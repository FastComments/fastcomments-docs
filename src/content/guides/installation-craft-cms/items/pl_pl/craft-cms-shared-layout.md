Gdy kilka sekcji współdzieli ten sam szablon układu, widżet można dodać raz do układu zamiast do każdego szablonu wpisu. Układ jest również renderowany dla szablonów, które nie należą do wpisu, więc zawiń kod w sprawdzenie zmiennej `entry`:

[inline-code-attrs-start title = 'Fragment kodu układu Craft CMS'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Craft udostępnia zmienną `entry`, gdy renderuje żądanie dla adresu URL wpisu. Obejmuje to wpisy w sekcjach pojedynczych, na przykład stronę główną zbudowaną jako single, więc te strony również wyświetlają widżet. Aby ograniczyć komentarze do konkretnych sekcji, dodaj widżet do szablonów tych sekcji zgodnie z opisem w [Add the Widget to the Entry Template](#craft-cms-add-widget).

Szablon, który przypisuje własną zmienną o nazwie `entry` za pomocą `{% set %}`, również przejdzie to sprawdzenie.

Użyj tej metody albo metody per-sekcja, ale nie obu jednocześnie, aby widżet nie został wyświetlony dwa razy na tej samej stronie.
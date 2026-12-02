Når flere sektioner deler et layoutskabelon, kan widgetten tilføjes til layoutet én gang i stedet for til hver indgangsskabelon. Layoutet renderes også for skabeloner, der ikke tilhører en indgang, så omslut koden med en kontrol af variablen `entry`:

[inline-code-attrs-start title = 'Craft CMS Layout-uddrag'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Craft giver variablen `entry`, når den renderer en forespørgsel til en indgangs URL. Dette omfatter indgange i single-sektioner, såsom en forside bygget som en single, så disse sider viser også widgetten. For at begrænse kommentarer til specifikke sektioner, tilføj i stedet widgetten til disse sektioners skabeloner som beskrevet i [Tilføj widgetten til indgangsskabelonen](#craft-cms-add-widget).

En skabelon, der tildeler sin egen variabel ved navn `entry` med `{% set %}`, består også denne kontrol.

Brug enten denne metode eller metoden pr. sektion, ikke begge, så widgetten ikke outputtes to gange på samme side.
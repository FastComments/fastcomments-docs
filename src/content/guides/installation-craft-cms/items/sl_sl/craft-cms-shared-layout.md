Ko več sekcij uporablja isto predlogo postavitve, lahko widget dodate enkrat v postavitev namesto v vsako predlogo vnosov. Postavitev se izriše tudi za predloge, ki ne pripadajo vnosu, zato kodo ovijte v preverjanje spremenljivke `entry`:

[inline-code-attrs-start title = 'Odlomek za Craft CMS postavitev'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Craft zagotovi spremenljivko `entry`, ko izriše zahtevo za URL vnosa. To vključuje vnose v posameznih sekcijah, kot je domača stran, zgrajena kot single, zato se widget prikaže tudi na teh straneh. Če želite omejiti komentarje na določene sekcije, dodajte widget v predloge teh sekcij, kot je opisano v [Dodajanje widgeta v predlogo vnosa](#craft-cms-add-widget), namesto tega.

Predloga, ki določi svojo spremenljivko z imenom `entry` prek `{% set %}`, prav tako uspešno prestane to preverjanje.

Uporabite bodisi to metodo bodisi metodo na nivoju sekcij, ne obeh, da se widget ne izpiše dvakrat na isti strani.
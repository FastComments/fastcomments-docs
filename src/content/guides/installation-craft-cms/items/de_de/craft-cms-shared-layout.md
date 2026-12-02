Wenn mehrere Abschnitte eine Layout-Vorlage gemeinsam nutzen, kann das Widget einmal zum Layout hinzugefügt werden, statt zu jeder Eintragsvorlage. Das Layout wird auch für Vorlagen gerendert, die nicht zu einem Eintrag gehören, also umschließen Sie den Code mit einer Prüfung auf die Variable `entry`:

[inline-code-attrs-start title = 'Craft CMS Layout-Snippet'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Craft stellt die Variable `entry` bereit, wenn es eine Anfrage für die URL eines Eintrags rendert. Dies umfasst Einträge in Single-Abschnitten, wie z. B. eine als Single aufgebaute Startseite, sodass diese Seiten das Widget ebenfalls anzeigen. Um Kommentare auf bestimmte Abschnitte zu beschränken, fügen Sie das Widget stattdessen wie in [Widget zur Eintragsvorlage hinzufügen](#craft-cms-add-widget) beschrieben zu den Vorlagen dieser Abschnitte hinzu.

Eine Vorlage, die mit `{% set %}` eine eigene Variable namens `entry` zuweist, besteht diese Prüfung ebenfalls.

Verwenden Sie entweder diese Methode oder die Methode pro Abschnitt, nicht beide, damit das Widget nicht zweimal auf derselben Seite ausgegeben wird.
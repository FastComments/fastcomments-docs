Derselbe Code kann unverändert in jede Seite eingefügt werden, die Kommentare benötigt. Jede Seite erhält ihren eigenen Kommentar-Thread, der durch die Adresse der Seite identifiziert wird.

Neocities liefert eine HTML-Datei ohne die Endung `.html` aus und leitet `/about.html` an `/about` weiter. Eine Seite hat daher eine Adresse und einen Thread.

Neocities hat keine Seitenvorlagen, daher wird der Code in jede HTML-Datei separat eingefügt. Eine Website, die mit einem Static Site Generator erstellt und zu Neocities hochgeladen wird, kann den Code einmalig in der Layout-Datei des Generators platzieren.

## Einen Thread Beibehalten, Wenn eine Datei Umbenannt Wird

Das Umbenennen oder Verschieben einer Datei ändert die Adresse der Seite. Die Seite zeigt dann einen neuen, leeren Thread, und die vorhandenen Kommentare bleiben an der alten Adresse angehängt.

Um die Kommentare unabhängig vom Dateinamen an einer Seite zu behalten, setzen Sie eine feste `urlId`:

[inline-code-attrs-start title = 'Neocities FastComments Code Mit Fester urlId'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: 'about'
    });
</script>
[inline-code-end]

Verwenden Sie auf jeder Seite eine andere `urlId`. Seiten, die dieselbe `urlId` verwenden, zeigen denselben Thread. Details finden Sie unter [Wie Kommentare mit Seiten und Artikeln verknüpft sind](/guide-customizations-and-configuration.html#url-id).
Kopiere den folgenden Code in das Popup `Custom Code`:

[inline-code-attrs-start title = 'FastComments Teachable Lesson Snippet'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
        // Verwende in jeder Lektion einen anderen Wert.
        var LESSON_ID = 'my-course-lesson-1';

        function tryLoad() {
            var container = document.getElementById('fastcomments-widget');
            if (!container || !window.FastCommentsUI) {
                return setTimeout(tryLoad, 500);
            }
            if (container.fastCommentsSetup) {
                return;
            }
            var pageUrl = window.location.href;
            var pageTitle = document.title;
            try {
                pageUrl = window.top.location.href;
                pageTitle = window.top.document.title;
            } catch (e) {
                // Ein Cross-Origin-Frame kann die übergeordnete Seite nicht lesen; behalte die Werte des Frames.
            }
            window.FastCommentsUI(container, {
                tenantId: 'demo',
                urlId: LESSON_ID,
                url: pageUrl,
                pageTitle: pageTitle
            });
            container.fastCommentsSetup = true;
        }

        tryLoad();
    })();
</script>
[inline-code-end]

Wenn das Snippet `tenantId: 'demo'` enthält, bist du nicht bei FastComments angemeldet. Melde dich an und kopiere das Snippet erneut, oder ersetze `demo` durch deine Tenant-ID.

### Festlegen der Lesson-ID

Ändere `my-course-lesson-1` in einen Wert, der für die Lektion eindeutig ist, z. B. den Kursnamen gefolgt von der Lektionsnummer. Jede Lektion, die denselben Wert verwendet, zeigt denselben Kommentar-Thread.

Das Snippet setzt `urlId` explizit, statt es aus der Seitenadresse abzuleiten. Dadurch bleibt der Kommentar-Thread jeder Lektion getrennt, unabhängig davon, ob Teachable den Custom-Code-Block direkt in der Lektionsseite oder innerhalb eines Frames rendert. Die Werte `url` und `pageTitle`, die verwendet werden, um Kommentare in Benachrichtigungs-E-Mails und Moderationstools zurück zur Lektion zu verlinken, werden von der Lektionsseite gelesen, sofern der Browser dies zulässt.

Sobald der Code eingefügt ist, klicke auf `Save`.
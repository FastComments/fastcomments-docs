Frontends, die HTML aus einem Template rendern oder keine FastComments-Framework-Bibliothek verwenden, können das Widget mit dem FastComments VanillaJS-Skript laden. Das Template schreibt die `sys.id` des Eintrags in ein `data-entry-id`-Attribut auf dem Widget-Container, und das Skript übergibt sie als `urlId` an das Widget.

Fügen Sie Folgendes zum Template hinzu, das einen Eintrag rendert, an der Position, an der die Kommentare erscheinen sollen. Ersetzen Sie `ENTRY_ID` durch den Template-Ausdruck, der die `sys.id` des Eintrags ausgibt.

[inline-code-attrs-start title = 'Contentful FastComments Code'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget" data-entry-id="ENTRY_ID"></div>
<script>
    (function () {
        var container = document.getElementById('fastcomments-widget');
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: container.getAttribute('data-entry-id')
        });
    })();
</script>
[inline-code-end]

Wenn Sie bei FastComments angemeldet sind, enthält der obige Snippet Ihre Tenant-ID. Andernfalls ersetzen Sie `demo` durch Ihre Tenant-ID.

Für Konten in der EU-Region laden Sie das Skript von `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` und fügen Sie `region: 'eu'` zum Konfigurationsobjekt hinzu.

In einer Single-Page-Anwendung, die Einträge im Browser mit der `contentful`-Bibliothek abruft, übergeben Sie `entry.sys.id` direkt an `urlId`, statt es aus einem Attribut zu lesen.

FastComments bietet auch Bibliotheken für andere Frontend-Frameworks an. Jede davon akzeptiert eine `urlId`-Option, die die Eintrags-ID auf die gleiche Weise entgegennimmt:

- [Astro](/guide-lib-astro.html)
- [Vue](/guide-lib-vue-next.html)
- [React](/guide-lib-react.html)
Frontends, die HTML aus einem Template rendern oder keine FastComments-Framework-Bibliothek verwenden, können das Widget mit dem FastComments VanillaJS-Skript laden. Das Template schreibt die `uuid` der Story in ein `data-story-uuid`-Attribut auf dem Widget-Container, und das Skript übergibt sie als `urlId` an das Widget.

Fügen Sie Folgendes zum Template hinzu, das eine Story rendert, an der Position, an der die Kommentare erscheinen sollen. Ersetzen Sie `STORY_UUID` durch den Template-Ausdruck, der die `uuid` der Story ausgibt.

[inline-code-attrs-start title = 'Storyblok FastComments Code'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget" data-story-uuid="STORY_UUID"></div>
<script>
    (function () {
        var container = document.getElementById('fastcomments-widget');
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: container.getAttribute('data-story-uuid')
        });
    })();
</script>
[inline-code-end]

Wenn Sie bei FastComments angemeldet sind, enthält der obige Ausschnitt Ihre Tenant-ID. Andernfalls ersetzen Sie `demo` durch Ihre Tenant-ID.

Für Konten in der EU-Region laden Sie das Skript von `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` und fügen Sie `region: 'eu'` zum Konfigurationsobjekt hinzu.

In einer Single-Page-Anwendung, die Stories im Browser abruft, übergeben Sie `story.uuid` direkt an `urlId`, statt es aus einem Attribut zu lesen. `@storyblok/api-client` unterstützt aktuelle Versionen von Chrome, Edge, Firefox und Safari.

FastComments bietet auch Bibliotheken für andere Frontend-Frameworks an. Jede davon akzeptiert eine `urlId`-Option, die die Story-UUID auf dieselbe Weise entgegennimmt:

- [Astro](/guide-lib-astro.html)
- [Vue](/guide-lib-vue-next.html)
- [React](/guide-lib-react.html)
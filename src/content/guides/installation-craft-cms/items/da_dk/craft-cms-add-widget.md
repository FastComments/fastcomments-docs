Åbn entry-skabelonen og tilføj følgende kode, hvor kommentarerne skal vises, normalt efter entry-body.

[inline-code-attrs-start title = 'Craft CMS Entry Template Snippet'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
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
[inline-code-end]

Erstat `demo` med dit tenant-ID, som vises i [kodesnippet i din FastComments-konto](https://fastcomments.com/auth/my-account/get-acct-code).

Hvis skabelonen udvider et layout med `{% extends %}`, skal koden placeres inde i den `{% block %}`, der udsender sidens indhold. Twig tillader ikke, at en skabelon, der udvider en anden skabelon, udsender indhold uden for blocks.

Snippeten bruger disse entry-egenskaber:

- `entry.id`: entryens element-ID. Det bruges som [urlId](/guide-customizations-and-configuration.html#url-id), så tråden forbliver knyttet til entryen, når dens slug eller sektionens `Entry URI Format` ændres.
- `entry.url`: entryens fulde URL. FastComments bruger den til at linke til entryen fra notifikations-e-mails og moderationssiden.
- `entry.title`: entryens titel, som gemmes sammen med tråden til brug i værktøjer til moderation.

Filtret `e('js')` escaper værdierne, så anførselstegn i en titel eller URL ikke ødelægger JavaScript-strengen.

Gem skabelonen og indlæs en entry fra sektionen. Kommentar-widgetten vises, hvor koden blev tilføjet.
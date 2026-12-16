The same code can be pasted unchanged into every page that needs comments. Each page gets its own comment thread, identified by the address of the page.

Neocities serves an HTML file without its `.html` extension and redirects `/about.html` to `/about`. A page therefore has one address and one thread.

Neocities does not have page templates, so the code is added to each HTML file separately. A site that is built with a static site generator and uploaded to Neocities can place the code once in the generator's layout file.

## Keeping a Thread When a File Is Renamed

Renaming or moving a file changes the address of the page. The page then shows a new, empty thread, and the existing comments stay attached to the old address.

To keep the comments attached to a page regardless of its file name, set a fixed `urlId`:

[inline-code-attrs-start title = 'Neocities FastComments Code With a Fixed urlId'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Use a different `urlId` on each page. Pages that use the same `urlId` show the same thread. See [How Comments are Tied to Pages and Articles](/guide-customizations-and-configuration.html#url-id) for details.

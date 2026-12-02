Frontends that do not use React, such as Astro, Nuxt, or server-rendered templates, can load the widget with the FastComments script. The template that renders the entry writes the entry's `documentId` into a `data-entry-id` attribute, and the script passes it to the widget as `urlId`:

[inline-code-attrs-start title = 'Strapi FastComments Code'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget" data-entry-id="ENTRY_DOCUMENT_ID"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        var container = document.getElementById('fastcomments-widget');
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: container.getAttribute('data-entry-id'),
            url: window.location.origin + window.location.pathname
        });
    })();
</script>
[inline-code-end]

If you are logged in to FastComments, the snippet above contains your tenant ID. Otherwise, replace `demo` with your tenant ID.

Replace `ENTRY_DOCUMENT_ID` with the template expression for the entry's `documentId`. For example, in an Astro component the attribute is written as `data-entry-id={article.documentId}`, and in a Vue template as `:data-entry-id="article.documentId"`.

If your FastComments account is in the EU region, load the script from `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` and add `region: 'eu'` to the object passed to `window.FastCommentsUI`.

FastComments also provides component libraries for other frameworks, including [Astro](/guide-lib-astro.html), [Vue](/guide-lib-vue-next.html), and [Svelte](/guide-lib-svelte.html). With these libraries, pass the `documentId` as the `urlId` option of the comment widget.

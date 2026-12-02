Frontends that render HTML from a template, or that do not use a FastComments framework library, can load the widget with the FastComments VanillaJS script. The template writes the story's `uuid` into a `data-story-uuid` attribute on the widget container, and the script passes it to the widget as the `urlId`.

Add the following to the template that renders a story, at the position where the comments should appear. Replace `STORY_UUID` with the template expression that outputs the story's `uuid`.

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

If you are logged in to FastComments, the snippet above contains your tenant ID. Otherwise, replace `demo` with your tenant ID.

For accounts in the EU region, load the script from `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` and add `region: 'eu'` to the configuration object.

In a single-page application that fetches stories in the browser, pass `story.uuid` to `urlId` directly instead of reading it from an attribute. `@storyblok/api-client` supports current versions of Chrome, Edge, Firefox, and Safari.

FastComments also has libraries for other frontend frameworks. Each of them accepts a `urlId` option that takes the story UUID in the same way:

- [Astro](/guide-lib-astro.html)
- [Vue](/guide-lib-vue-next.html)
- [React](/guide-lib-react.html)

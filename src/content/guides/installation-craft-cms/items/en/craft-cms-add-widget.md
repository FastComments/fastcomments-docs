Open the entry template and add the following code where the comments should appear, usually after the entry body.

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

Replace `demo` with your tenant ID, which is shown in the [code snippet in your FastComments account](https://fastcomments.com/auth/my-account/get-acct-code).

If the template extends a layout with `{% extends %}`, place the code inside the `{% block %}` that outputs the page content. Twig does not allow a template that extends another template to output content outside of blocks.

The snippet uses these entry properties:

- `entry.id`: the entry's element ID. It is used as the [urlId](/guide-customizations-and-configuration.html#url-id), so the thread stays attached to the entry when its slug or the section's `Entry URI Format` changes.
- `entry.url`: the entry's full URL. FastComments uses it to link to the entry from notification emails and the moderation page.
- `entry.title`: the entry's title, stored with the thread for use in moderation tools.

The `e('js')` filter escapes the values so that quotes in a title or URL do not break the JavaScript string.

Save the template and load an entry from the section. The comment widget appears where the code was added.

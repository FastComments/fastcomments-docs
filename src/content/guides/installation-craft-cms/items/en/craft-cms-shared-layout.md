When several sections share a layout template, the widget can be added to the layout once instead of to each entry template. The layout is also rendered for templates that do not belong to an entry, so wrap the code in a check for the `entry` variable:

[inline-code-attrs-start title = 'Craft CMS Layout Snippet'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Craft provides the `entry` variable when it renders a request for an entry's URL. This includes entries in single sections, such as a homepage built as a single, so those pages also show the widget. To limit comments to specific sections, add the widget to those sections' templates as described in [Add the Widget to the Entry Template](#craft-cms-add-widget) instead.

A template that assigns its own variable named `entry` with `{% set %}` also passes this check.

Use either this method or the per-section method, not both, so the widget is not output twice on the same page.

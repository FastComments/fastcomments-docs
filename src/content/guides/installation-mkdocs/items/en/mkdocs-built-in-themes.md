The `mkdocs` and `readthedocs` themes do not have a template for comments. The widget is added by extending the `content` block in `main.html`.

In the root folder of your project (the folder that contains `mkdocs.yml`), create a folder named `overrides`. Set it as the `custom_dir` of the theme in `mkdocs.yml`:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
site_url: https://example.com/

theme:
  name: mkdocs
  custom_dir: overrides
[inline-code-end]

For the Read the Docs theme, use `name: readthedocs`. Set `site_url` to the address the site is published at, so that FastComments receives the full URL of each page.

Create `overrides/main.html` with the following content:

[inline-code-attrs-start title = 'overrides/main.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% extends "base.html" %}

{% block content %}
{{ super() }}
{% if page and page.meta.comments %}
<div class="col-md-9 offset-md-3">
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: {{ (page.meta.comments_id or "/" ~ page.url) | tojson }},
            {% if page.canonical_url %}
            url: {{ page.canonical_url | tojson }},
            {% endif %}
            pageTitle: {{ page.title | striptags | tojson }}
        });
    </script>
</div>
{% endif %}
{% endblock %}
[inline-code-end]

Replace `demo` with your tenant ID, which is shown in the [code snippet in your FastComments account](https://fastcomments.com/auth/my-account/get-acct-code).

`{{ super() }}` outputs the theme's original page content, and the widget is placed after it. The `col-md-9 offset-md-3` classes align the widget with the content column of the `mkdocs` theme. They have no effect in the `readthedocs` theme.

If `overrides/main.html` already exists, add the `content` block to the existing file.

#### Choose the Pages

The widget appears on pages that set `comments: true` in their front matter:

[inline-code-attrs-start title = 'Page Front Matter'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
---

# Page title
[inline-code-end]

To show comments on every page except those that set `comments: false`, change the condition in `main.html`:

[inline-code-attrs-start title = 'Condition for All Pages'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page and page.meta.comments != false %}
[inline-code-end]

#### Dark Mode

The widget detects a dark page background when the page loads. If `user_color_mode_toggle` is enabled in the `mkdocs` theme and a visitor changes the color mode, the widget changes on the next page load. To change it immediately, call the widget's `update` function as described in [Toggling Dark Mode](/guide-customizations-and-configuration.html#has-dark-background-toggle).

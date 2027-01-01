Copy the following code into `theme_overrides/article.html`:

[inline-code-attrs-start title = 'theme_overrides/article.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% extends "!theme/article.html" %}

{% block content %}
{{ super() }}
{% if article.status != "draft" and article.comments|default("true")|lower != "false" %}
<div id="fastcomments-widget" class="body"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: {{ article.slug|tojson }},
        {% if SITEURL.startswith("http") %}
        url: {{ (SITEURL ~ "/" ~ article.url)|tojson }},
        {% endif %}
        pageTitle: {{ article.title|striptags|tojson }}
    });
</script>
{% endif %}
{% endblock %}
[inline-code-end]

Replace `demo` with your tenant ID, which is shown in the [code snippet in your FastComments account](https://fastcomments.com/auth/my-account/get-acct-code).

If your account is in the EU region, change the script address to `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` and add `region: 'eu'` to the configuration object.

The template works as follows:

- `{% extends "!theme/article.html" %}` extends the article template of the active theme. `{{ super() }}` outputs the theme's original article, and the widget is placed after it.
- The `{% if %}` condition leaves out drafts and articles that [turn comments off](#pelican-disable-per-article).
- `urlId` identifies the comment thread of the article. It is set to the article's slug. See [Slugs and Translations](#pelican-slugs-and-translations).
- `url` is the full URL of the article, which FastComments uses for links in notification emails and on the moderation page. It is included only when `SITEURL` is a full address.
- The `tojson` filter outputs each value as a quoted and escaped JavaScript string, so do not add quotes around it.
- The `body` class gives the widget the width of the content column in the `notmyidea` theme.

#### Themes With a Different Structure

The code requires the theme's `article.html` to define a block named `content`, as the included `notmyidea` and `simple` themes do. If the widget does not appear, open the theme's `article.html` and use the name of the block that contains the article.

If the theme does not have its own `article.html`, Pelican uses the one from the `simple` theme. In that case, change the first line to `{% extends "!simple/article.html" %}`.

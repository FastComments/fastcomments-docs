Wagtail renders each page type with a template named after the page model. A `BlogPage` model in an app named `blog` uses `blog/templates/blog/blog_page.html`, unless the model sets a different `template`.

Open the template of the page type that should have comments, and include the comments template where the comments should appear:

[inline-code-attrs-start title = 'blog/templates/blog/blog_page.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% extends "base.html" %}
{% load wagtailcore_tags %}

{% block content %}
    <h1>{{ page.title }}</h1>

    {{ page.body|richtext }}

    {% include "includes/fastcomments.html" %}
{% endblock %}
[inline-code-end]

The rest of this template is an example. Keep your own markup and add only the `{% include %}` line. The line must be inside a `{% block %}`, because Django does not output content that is outside of a block in a template that extends another template.

Repeat this step for each page type that should have comments. Include the template once per page.

The included template reads the `page` and `request` variables from the page template. Wagtail provides `page` in every page template. The `request` variable requires the `django.template.context_processors.request` context processor, which is enabled in projects created with `wagtail start`.

Deploy the template changes and open a published page. The comment widget appears where the template was included.

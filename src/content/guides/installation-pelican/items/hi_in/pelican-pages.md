Pelican पेज (जैसे about पेज) को `article.html` के बजाय `page.html` टेम्पलेट के साथ रेंडर करता है। पेजों पर कमेंट दिखाने के लिए, `theme_overrides/page.html` फ़ाइल निम्नलिखित सामग्री के साथ बनाएं:

[inline-code-attrs-start title = 'theme_overrides/page.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% extends "!theme/page.html" %}

{% block content %}
{{ super() }}
{% if page.status != "draft" and page.comments|default("true")|lower != "false" %}
<div id="fastcomments-widget" class="body"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: {{ ("page-" ~ page.slug)|tojson }},
        {% if SITEURL.startswith("http") %}
        url: {{ (SITEURL ~ "/" ~ page.url)|tojson }},
        {% endif %}
        pageTitle: {{ page.title|striptags|tojson }}
    });
</script>
{% endif %}
{% endblock %}
[inline-code-end]

`demo` को अपने tenant ID से बदलें। `page-` प्रीफ़िक्स पेज के थ्रेड को उसी slug वाले आर्टिकल के थ्रेड से अलग रखता है।

`Comments: false` मेटाडेटा फ़ील्ड पेजों पर उसी तरह काम करता है जैसे आर्टिकल्स पर।
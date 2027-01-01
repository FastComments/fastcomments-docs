Pelican מרנדר דפים, כגון דף אודות, באמצעות התבנית `page.html` במקום `article.html`. כדי להציג תגובות בדפים, צרו `theme_overrides/page.html` עם התוכן הבא:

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

החליפו את `demo` במזהה ה-tenant שלכם. הקידומת `page-` שומרת על פתיל התגובות של דף נפרד מהפתיל של מאמר עם אותו slug.

השדה `Comments: false` במטא-דאטה עובד בדפים באותו אופן כמו במאמרים.
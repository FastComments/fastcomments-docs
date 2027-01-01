Το Pelican αποδίδει σελίδες, όπως μια σελίδα "about", με το πρότυπο `page.html` αντί για το `article.html`. Για να εμφανίσετε σχόλια σε σελίδες, δημιουργήστε το `theme_overrides/page.html` με το εξής περιεχόμενο:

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

Αντικαταστήστε το `demo` με το tenant ID σας. Το πρόθεμα `page-` κρατά το νήμα μιας σελίδας ξεχωριστό από το νήμα ενός άρθρου με το ίδιο slug.

Το πεδίο μεταδεδομένων `Comments: false` λειτουργεί στις σελίδες με τον ίδιο τρόπο όπως στα άρθρα.
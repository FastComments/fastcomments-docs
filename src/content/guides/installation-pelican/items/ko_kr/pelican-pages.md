Pelican은 소개 페이지 같은 페이지를 `article.html` 대신 `page.html` 템플릿으로 렌더링합니다. 페이지에 댓글을 표시하려면 다음 내용으로 `theme_overrides/page.html`을 생성하세요:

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

`demo`를 여러분의 테넌트 ID로 교체하세요. `page-` 접두사는 페이지의 스레드가 동일한 슬러그를 가진 아티클의 스레드와 분리되도록 유지합니다.

`Comments: false` 메타데이터 필드는 아티클과 동일한 방식으로 페이지에서 작동합니다.
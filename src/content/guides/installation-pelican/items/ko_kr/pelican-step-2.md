다음 코드를 `theme_overrides/article.html`에 복사하세요:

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

`demo`를 여러분의 테넌트 ID로 교체하세요. 테넌트 ID는 [FastComments 계정의 코드 스니펫](https://fastcomments.com/auth/my-account/get-acct-code)에서 확인할 수 있습니다.

계정이 EU 리전에 있는 경우, 스크립트 주소를 `https://cdn-eu.fastcomments.com/js/embed-v2.min.js`로 변경하고 설정 객체에 `region: 'eu'`를 추가하세요.

이 템플릿은 다음과 같이 작동합니다:

- `{% extends "!theme/article.html" %}`는 활성 테마의 아티클 템플릿을 확장합니다. `{{ super() }}`는 테마의 원본 아티클을 출력하며, 위젯은 그 뒤에 배치됩니다.
- `{% if %}` 조건은 초안 및 [댓글을 끈](#pelican-disable-per-article) 아티클을 제외합니다.
- `urlId`는 아티클의 댓글 스레드를 식별합니다. 아티클의 slug로 설정됩니다. [Slugs and Translations](#pelican-slugs-and-translations)를 참조하세요.
- `url`은 아티클의 전체 URL로, FastComments는 알림 이메일 및 검토 페이지의 링크에 이를 사용합니다. `SITEURL`이 전체 주소인 경우에만 포함됩니다.
- `tojson` 필터는 각 값을 따옴표로 묶고 이스케이프된 JavaScript 문자열로 출력하므로, 주위에 따옴표를 추가하지 마세요.
- `body` 클래스는 `notmyidea` 테마에서 위젯에 콘텐츠 열의 너비를 부여합니다.

#### 구조가 다른 테마

이 코드는 테마의 `article.html`이 `content`라는 이름의 블록을 정의할 것을 요구합니다. 포함된 `notmyidea` 및 `simple` 테마는 그렇게 합니다. 위젯이 나타나지 않으면 테마의 `article.html`을 열어 아티클이 포함된 블록의 이름을 사용하세요.

테마에 자체 `article.html`이 없는 경우, Pelican은 `simple` 테마의 것을 사용합니다. 이 경우 첫 번째 줄을 `{% extends "!simple/article.html" %}`로 변경하세요.
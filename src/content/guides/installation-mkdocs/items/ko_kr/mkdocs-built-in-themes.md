`mkdocs`와 `readthedocs` 테마에는 댓글용 템플릿이 없습니다. 위젯은 `main.html`에서 `content` 블록을 확장하여 추가합니다.

프로젝트의 루트 폴더(`mkdocs.yml`이 있는 폴더)에 `overrides`라는 이름의 폴더를 생성합니다. 그리고 `mkdocs.yml`에서 테마의 `custom_dir`로 설정합니다:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
site_url: https://example.com/

theme:
  name: mkdocs
  custom_dir: overrides
[inline-code-end]

Read the Docs 테마의 경우 `name: readthedocs`를 사용합니다. FastComments가 각 페이지의 전체 URL을 받을 수 있도록 `site_url`을 사이트가 게시되는 주소로 설정합니다.

다음 내용으로 `overrides/main.html`을 생성합니다:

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

`demo`를 [FastComments 계정의 코드 스니펫](https://fastcomments.com/auth/my-account/get-acct-code)에 표시되는 테넌트 ID로 교체하세요.

`{{ super() }}`는 테마의 원래 페이지 콘텐츠를 출력하며, 위젯은 그 뒤에 배치됩니다. `col-md-9 offset-md-3` 클래스는 위젯을 `mkdocs` 테마의 콘텐츠 열에 정렬합니다. `readthedocs` 테마에서는 이 클래스가 효과가 없습니다.

`overrides/main.html`이 이미 존재하는 경우, 기존 파일에 `content` 블록을 추가하세요.

#### 페이지 선택하기

위젯은 front matter에서 `comments: true`를 설정한 페이지에 표시됩니다:

[inline-code-attrs-start title = '페이지 Front Matter'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
---

# Page title
[inline-code-end]

`comments: false`를 설정한 페이지를 제외한 모든 페이지에 댓글을 표시하려면 `main.html`의 조건을 변경하세요:

[inline-code-attrs-start title = '모든 페이지에 대한 조건'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page and page.meta.comments != false %}
[inline-code-end]

#### 다크 모드

위젯은 페이지가 로드될 때 어두운 페이지 배경을 감지합니다. `mkdocs` 테마에서 `user_color_mode_toggle`이 활성화되어 있고 방문자가 색상 모드를 변경하면, 위젯은 다음 페이지 로드 시 변경됩니다. 즉시 변경하려면 [다크 모드 전환](/guide-customizations-and-configuration.html#has-dark-background-toggle)에 설명된 대로 위젯의 `update` 함수를 호출하세요.
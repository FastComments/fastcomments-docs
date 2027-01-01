여러 페이지 유형에서 사용할 수 있도록 위젯 코드만 포함하는 템플릿을 만듭니다. `wagtail start mysite`로 생성한 프로젝트에서 프로젝트 전체 템플릿은 `mysite/templates/`에 위치합니다. 다음 내용으로 `mysite/templates/includes/fastcomments.html` 파일을 생성합니다:

[inline-code-attrs-start title = 'includes/fastcomments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtailcore_tags %}
{% if not request.is_preview %}
    {% fullpageurl page as page_url %}
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: '{{ page.pk|stringformat:"s" }}',
            {% if page_url %}url: '{{ page_url|escapejs }}',{% endif %}
            pageTitle: '{{ page.title|escapejs }}'
        });
    </script>
{% endif %}
[inline-code-end]

`demo`를 여러분의 테넌트 ID로 교체하세요. 테넌트 ID는 [FastComments 계정의 코드 스니펫](https://fastcomments.com/auth/my-account/get-acct-code)에서 확인할 수 있습니다.

FastComments 계정이 EU 리전에 있는 경우, 스크립트를 `https://cdn-eu.fastcomments.com/js/embed-v2.min.js`에서 로드하고 설정 객체에 `region: 'eu'`를 추가하세요.

#### 템플릿의 값들

- `page.pk`는 페이지의 ID입니다. 댓글 스레드를 식별하는 [urlId](/guide-customizations-and-configuration.html#url-id)로 사용됩니다. 페이지의 슬러그가 변경되어도 스레드는 해당 페이지에 계속 연결됩니다.
- `fullpageurl`은 페이지의 절대 URL을 출력합니다. FastComments는 이를 알림 이메일 및 검토 링크에 사용합니다.
- `page.title`은 스레드와 함께 저장되어 검토 도구에서 사용됩니다.

`stringformat:"s"` 필터는 숫자 형식 없이 ID를 출력합니다. Django의 `USE_THOUSAND_SEPARATOR` 설정이 활성화된 경우 `{{ page.pk }}`가 `1,234`로 렌더링될 수 있으며, 이는 스레드의 식별자를 변경하게 됩니다. `escapejs` 필터는 따옴표 및 기타 문자를 이스케이프 처리하여 제목이나 URL이 JavaScript 문자열을 깨뜨리지 않도록 합니다.

#### 사이트 호스트명

Wagtail은 사이트 레코드의 `Hostname`과 `Port`를 기반으로 절대 URL을 생성하며, 이는 Wagtail 관리자의 `Settings` → `Sites`에서 편집할 수 있습니다. 새로 생성된 Wagtail 프로젝트에는 호스트명이 `localhost`인 사이트 레코드가 있습니다. 호스트명을 여러분의 도메인으로 설정하고, 사이트가 HTTPS를 사용하는 경우 포트를 `443`으로 설정하세요. 다른 포트를 사용하면 Wagtail은 `http://`로 시작하는 URL을 생성합니다.

어떤 사이트 레코드에도 속하지 않는 페이지에 대해서는 Wagtail이 URL을 반환하지 않습니다. 이 경우 템플릿은 `url`을 생략합니다.

#### 미리보기

편집자가 페이지를 미리보기하면 Wagtail은 `request.is_preview`를 true로 설정하며, 템플릿은 미리보기에서 위젯을 출력하지 않습니다. 저장되지 않은 새 페이지는 아직 ID가 없으므로 해당 미리보기에는 로드할 스레드가 없습니다. 위젯을 확인하려면 게시된 페이지를 사용하세요.
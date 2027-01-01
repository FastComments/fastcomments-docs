Secure SSO를 사용하면 Django 사이트에 로그인한 방문자가 사이트 계정으로 댓글을 작성합니다. [FastComments Django 패키지](/guide-lib-django.html)는 서버에서 서명된 SSO 데이터를 생성하고 템플릿 태그로 위젯을 출력합니다.

이 패키지는 Django 4.2, 5.0, 5.1, 5.2를 지원하며 Python 3.10 이상이 필요합니다. Wagtail 8.1은 Django 5.2, 6.0, 6.1을 지원하므로, Wagtail 8.1 환경에서 이 패키지는 Django 5.2를 사용하는 프로젝트에 적용됩니다. 다른 Django 버전에서는 [Secure SSO 문서](/guide-customizations-and-configuration.html#sso-secure)에 설명된 대로 자체 서버 코드에서 SSO 데이터를 생성하세요.

#### 댓글 템플릿에서 패키지 사용하기

[패키지 문서](/guide-lib-django.html)에 설명된 대로 패키지를 설치하고 `INSTALLED_APPS`에 `fastcomments_django`를 추가하세요. 그런 다음 설정 파일에 다음 설정을 추가합니다:

[inline-code-attrs-start title = 'FastComments 설정'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import os

FASTCOMMENTS = {
    "TENANT_ID": os.environ["FASTCOMMENTS_TENANT_ID"],
    "API_KEY": os.environ["FASTCOMMENTS_API_KEY"],
    "SSO": {
        "ENABLED": True,
        "MODE": "secure",
    },
}
[inline-code-end]

`API_KEY`는 [FastComments API 시크릿](https://fastcomments.com/auth/my-account/api-secret)입니다. 템플릿이나 JavaScript에 출력하지 마세요.

`includes/fastcomments.html`의 내용을 다음 템플릿 태그로 교체하세요:

[inline-code-attrs-start title = 'includes/fastcomments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtailcore_tags fastcomments %}
{% if not request.is_preview %}
    {% fullpageurl page as page_url %}
    {% fastcomments url_id=page.pk|stringformat:"s" url=page_url pageTitle=page.title %}
{% endif %}
[inline-code-end]

위젯의 로그인 및 로그아웃 링크는 `login`과 `logout`이라는 이름의 Django URL 패턴을 사용합니다. 프로젝트에서 다른 URL을 사용하는 경우 `SSO` 설정에서 `LOGIN_URL`과 `LOGOUT_URL`을 지정하세요.

이 태그는 요청에서 로그인한 사용자를 읽어옵니다. Wagtail 관리자 계정은 Django 사용자이므로, 관리자 페이지에 로그인한 편집자는 공개 사이트에서도 해당 계정으로 댓글을 작성합니다.

기본적으로 이 패키지는 Django 사용자의 기본 키를 FastComments 사용자 ID로 사용합니다. 패키지 문서에서 ID, 이름, 아바타를 다른 필드에 매핑하는 방법을 설명합니다. 나중에 ID를 변경하면 사용자가 기존 댓글과 분리되므로, 출시 전에 ID를 선택하세요.

이 템플릿의 출력에는 로그인한 사용자의 데이터가 포함되어 있습니다. 캐시된 템플릿 조각 안에 넣거나 사용자 간에 공유되는 페이지 캐시에서 제공하지 마세요.
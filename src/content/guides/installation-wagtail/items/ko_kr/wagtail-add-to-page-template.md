Wagtail은 각 페이지 타입을 페이지 모델의 이름을 따서 명명된 템플릿으로 렌더링합니다. `blog`라는 앱의 `BlogPage` 모델은 모델이 다른 `template`을 설정하지 않는 한 `blog/templates/blog/blog_page.html`을 사용합니다.

댓글이 있어야 하는 페이지 타입의 템플릿을 열고, 댓글이 나타나야 하는 위치에 댓글 템플릿을 포함시킵니다:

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

이 템플릿의 나머지 부분은 예시입니다. 기존 마크업을 유지하고 `{% include %}` 줄만 추가하세요. 이 줄은 반드시 `{% block %}` 내부에 있어야 합니다. Django는 다른 템플릿을 확장(extends)하는 템플릿에서 블록 외부의 내용은 출력하지 않기 때문입니다.

댓글이 있어야 하는 각 페이지 타입에 대해 이 단계를 반복합니다. 페이지당 한 번씩 템플릿을 포함시킵니다.

포함된 템플릿은 페이지 템플릿에서 `page`와 `request` 변수를 읽습니다. Wagtail은 모든 페이지 템플릿에서 `page`를 제공합니다. `request` 변수는 `django.template.context_processors.request` 컨텍스트 프로세서가 필요하며, 이는 `wagtail start`로 생성된 프로젝트에서 기본적으로 활성화되어 있습니다.

템플릿 변경 사항을 배포하고 게시된 페이지를 엽니다. 템플릿이 포함된 위치에 댓글 위젯이 나타납니다.
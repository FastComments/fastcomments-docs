comments 템플릿은 각 페이지마다 다른 `urlId`를 출력합니다. 이 템플릿이 캐시된 템플릿 조각 안에 포함되어 있다면, 캐시 키가 페이지를 식별해야 합니다. 그렇지 않으면 한 페이지를 위해 캐시된 조각이 다른 페이지에서도 출력되어, 해당 페이지들이 첫 번째 페이지의 댓글을 보여주게 됩니다.

Wagtail의 `{% wagtailpagecache %}` 태그는 캐시 키에 페이지와 사이트를 포함합니다:

[inline-code-attrs-start title = '댓글이 포함된 캐시된 조각'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtail_cache %}

{% wagtailpagecache 500 comments %}
    {% include "includes/fastcomments.html" %}
{% endwagtailpagecache %}
[inline-code-end]

`{% wagtailcache %}`를 사용할 경우, 페이지 ID를 추가 인수로 전달하세요. 예: `{% wagtailcache 500 comments page.pk %}`.

두 Wagtail 태그 모두 미리보기에서는 캐시를 건너뜁니다. Django 자체의 `{% cache %}` 태그는 그렇지 않으므로, 미리보기에서 위젯 없이 조각이 저장되어 게시된 페이지에 출력될 수 있습니다. comments 템플릿이 포함된 조각에는 Wagtail 태그 중 하나를 사용하거나, `{% include %}` 줄을 캐시된 조각 밖에 배치하세요.

댓글은 브라우저가 FastComments에서 불러오므로, 캐시된 페이지와 조각을 지우지 않고도 새 댓글이 표시됩니다.
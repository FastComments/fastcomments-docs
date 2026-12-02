여러 섹션이 동일한 레이아웃 템플릿을 공유하는 경우, 각 엔트리 템플릿에 추가하는 대신 위젯을 레이아웃에 한 번만 추가할 수 있습니다. 레이아웃은 엔트리에 속하지 않는 템플릿에 대해서도 렌더링되므로, `entry` 변수를 확인하는 조건으로 코드를 감싸야 합니다:

[inline-code-attrs-start title = 'Craft CMS 레이아웃 스니펫'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if entry is defined %}
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: '{{ entry.id }}',
            url: '{{ entry.url|e('js') }}',
            pageTitle: '{{ entry.title|e('js') }}'
        });
    </script>
{% endif %}
[inline-code-end]

Craft는 엔트리의 URL에 대한 요청을 렌더링할 때 `entry` 변수를 제공합니다. 여기에는 싱글(single)로 구성된 홈페이지와 같은 싱글 섹션의 엔트리도 포함되므로, 해당 페이지에서도 위젯이 표시됩니다. 댓글을 특정 섹션으로 제한하려면, 대신 [엔트리 템플릿에 위젯 추가](#craft-cms-add-widget)에서 설명한 대로 해당 섹션의 템플릿에 위젯을 추가하세요.

`{% set %}`을 사용하여 `entry`라는 이름의 변수를 직접 할당하는 템플릿도 이 검사를 통과합니다.

위젯이 같은 페이지에서 두 번 출력되지 않도록, 이 방법 또는 섹션별 방법 중 하나만 사용하세요.
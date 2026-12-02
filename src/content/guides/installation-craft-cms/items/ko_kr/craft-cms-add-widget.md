엔트리 템플릿을 열고 댓글이 표시될 위치, 보통 엔트리 본문 뒤에 다음 코드를 추가합니다.

[inline-code-attrs-start title = 'Craft CMS 엔트리 템플릿 스니펫'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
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
[inline-code-end]

`demo`를 여러분의 테넌트 ID로 교체하세요. 테넌트 ID는 [FastComments 계정의 코드 스니펫](https://fastcomments.com/auth/my-account/get-acct-code)에서 확인할 수 있습니다.

템플릿이 `{% extends %}`로 레이아웃을 확장하는 경우, 페이지 콘텐츠를 출력하는 `{% block %}` 내부에 코드를 배치하세요. Twig는 다른 템플릿을 확장하는 템플릿이 블록 외부에서 콘텐츠를 출력하는 것을 허용하지 않습니다.

이 스니펫은 다음 엔트리 속성을 사용합니다:

- `entry.id`: 엔트리의 엘리먼트 ID입니다. [urlId](/guide-customizations-and-configuration.html#url-id)로 사용되므로, 슬러그나 섹션의 `Entry URI Format`이 변경되어도 스레드가 엔트리에 계속 연결된 상태로 유지됩니다.
- `entry.url`: 엔트리의 전체 URL입니다. FastComments는 알림 이메일과 검토 페이지에서 엔트리로 연결하는 링크에 이를 사용합니다.
- `entry.title`: 엔트리의 제목으로, 검토 도구에서 사용하기 위해 스레드와 함께 저장됩니다.

`e('js')` 필터는 값을 이스케이프 처리하여 제목이나 URL의 따옴표가 JavaScript 문자열을 깨뜨리지 않도록 합니다.

템플릿을 저장하고 해당 섹션의 엔트리를 로드하세요. 코드가 추가된 위치에 댓글 위젯이 나타납니다.
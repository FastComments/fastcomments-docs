댓글이 필요한 모든 페이지에 동일한 코드를 수정 없이 붙여넣을 수 있습니다. 각 페이지는 페이지 주소로 식별되는 자체 댓글 스레드를 갖게 됩니다.

Neocities는 `.html` 확장자 없이 HTML 파일을 제공하며 `/about.html`을 `/about`으로 리디렉션합니다. 따라서 페이지는 하나의 주소와 하나의 스레드를 갖습니다.

Neocities에는 페이지 템플릿이 없으므로 코드를 각 HTML 파일에 개별적으로 추가해야 합니다. 정적 사이트 생성기로 빌드하여 Neocities에 업로드하는 사이트는 생성기의 레이아웃 파일에 코드를 한 번만 넣으면 됩니다.

## 파일 이름이 변경되어도 스레드 유지하기

파일의 이름을 바꾸거나 이동하면 페이지의 주소가 변경됩니다. 그러면 페이지에 새로운 빈 스레드가 표시되고, 기존 댓글은 이전 주소에 그대로 남아 있습니다.

파일 이름과 관계없이 댓글을 페이지에 계속 연결하려면 고정된 `urlId`를 설정하세요:

[inline-code-attrs-start title = '고정 urlId가 있는 Neocities FastComments 코드'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: 'about'
    });
</script>
[inline-code-end]

각 페이지마다 서로 다른 `urlId`를 사용하세요. 동일한 `urlId`를 사용하는 페이지는 동일한 스레드를 표시합니다. 자세한 내용은 [댓글이 페이지 및 아티클에 연결되는 방식](/guide-customizations-and-configuration.html#url-id)을 참조하세요.
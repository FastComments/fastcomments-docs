댓글 섹션이 위치할 자리, 예를 들어 닫는 `</body>` 태그 바로 앞에 다음 코드를 파일에 붙여넣습니다:

[inline-code-attrs-start title = 'Neocities FastComments 코드'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo'
    });
</script>
[inline-code-end]

FastComments에 로그인한 상태에서는 스니펫의 `demo` 자리에 여러분의 테넌트 ID가 포함되어 있습니다. 여전히 `tenantId: 'demo'`로 표시된다면, 로그인한 후 이 페이지를 새로고침하거나 `demo`를 여러분의 테넌트 ID로 교체하세요.

`<div>`는 위젯이 렌더링되는 컨테이너입니다. 댓글 섹션을 페이지의 다른 위치에 배치하려면 `<div>`를 옮기고 두 개의 `<script>` 태그는 그 뒤에 유지하면 됩니다.
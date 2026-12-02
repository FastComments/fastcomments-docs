테마 HTML에서 `{/block:Posts}` 닫는 태그를 찾습니다. Tumblr는 `{block:Posts}`와 `{/block:Posts}` 사이의 모든 내용을 게시물마다 한 번씩 렌더링합니다. 다음 코드를 `{/block:Posts}` 바로 앞에 붙여넣으세요:

[inline-code-attrs-start title = 'Tumblr FastComments 코드'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{block:PermalinkPage}
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{PostID}',
        url: {JSPermalink}
    });
</script>
{/block:PermalinkPage}
[inline-code-end]

FastComments에 로그인한 상태에서는 스니펫의 `demo` 자리에 여러분의 테넌트 ID가 포함되어 있습니다. 여전히 `tenantId: 'demo'`로 표시된다면, 로그인한 후 이 페이지를 새로고침하거나 `demo`를 여러분의 테넌트 ID로 직접 교체하세요.

결과를 확인하려면 `Update Preview`를 클릭하세요. 완료되면 뒤로 가기 화살표를 클릭한 다음 `Save`를 클릭하세요.

이 코드는 다음과 같이 작동합니다:

- `{block:PermalinkPage}`는 게시물 퍼머링크 페이지에서만 그 내용을 렌더링하므로, 여러 게시물을 나열하는 페이지에는 위젯이 추가되지 않습니다.
- `{PostID}`는 게시물의 숫자 ID이며 `urlId`로 사용됩니다. 퍼머링크가 변경되더라도 댓글 스레드는 해당 게시물에 계속 연결됩니다.
- `{JSPermalink}`는 게시물의 퍼머링크를 따옴표를 포함한 JavaScript 문자열로 출력합니다. 이 값은 알림 및 검수 도구에서 게시물로 연결되는 링크로 저장됩니다.

위젯을 퍼머링크 페이지의 다른 위치에 배치하려면, 코드를 `{block:Posts}` 블록 내부의 다른 위치로 옮기세요.
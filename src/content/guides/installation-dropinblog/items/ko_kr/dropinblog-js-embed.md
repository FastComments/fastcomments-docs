Smart Snippet은 DropInBlog를 JS 임베드 방식, 즉 DropInBlog의 `Code & Layout`에 있는 `Blog Script`와 `Blog Container`를 사용해 추가하는 사이트에서 작동합니다. DropInBlog가 댓글 섹션을 게시물 콘텐츠 바로 뒤에 배치하기 때문에 이 방법이 권장됩니다.

JS 임베드를 사용하는 사이트는 대신 FastComments 코드를 DropInBlog 코드 옆에 자체 페이지에 추가할 수 있습니다. 댓글 섹션을 블로그 컨테이너 밖에 배치해야 하는 경우, 예를 들어 DropInBlog가 렌더링하지 않는 페이지 레이아웃 영역에 배치해야 할 때 이 방법을 사용하세요. 두 방법을 모두 사용하면 댓글 섹션이 두 번 추가되므로 함께 사용하지 마세요.

DropInBlog는 게시물 목록과 모든 게시물을 같은 페이지에 표시하며, 주소에 `?p=`와 게시물의 slug를 추가하여 게시물을 엽니다. 다음 코드는 주소에 `?p=`가 포함된 경우에만 댓글 섹션을 로드하므로, 게시물 목록과 카테고리 페이지에는 댓글 섹션이 표시되지 않습니다. 블로그가 깔끔한 게시물 URL을 위해 DropInBlog의 SEO Supercharger를 사용하는 경우 주소에 `?p=`가 포함되지 않으므로, 대신 Smart Snippet을 사용하세요.

코드를 블로그 페이지의 HTML에 `Blog Container` 바로 뒤에 붙여넣으세요:

[inline-code-attrs-start title = 'FastComments가 포함된 DropInBlog JS 임베드'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="dib-posts"></div>
<div id="fastcomments-widget"></div>
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<script>
    if (new URLSearchParams(window.location.search).has('p')) {
        window.fcConfigs = [{
            target: '#fastcomments-widget',
            tenantId: 'demo'
        }];
    }
</script>
[inline-code-end]

첫 번째 줄은 이미 페이지에 있는 `Blog Container`입니다. DropInBlog의 `Blog Script`는 원래 위치에 그대로 두세요.

이 방법을 사용하면 댓글 섹션이 `Back to Blog` 링크와 관련 게시물을 포함하여 DropInBlog가 게시물을 위해 렌더링하는 모든 요소 아래에 나타납니다. 게시물 콘텐츠 바로 뒤에 표시하려면 Smart Snippet을 사용하세요.
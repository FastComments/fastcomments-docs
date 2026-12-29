스니펫 편집기가 열립니다. 콘텐츠 영역 위에서 `Code View`를 선택한 다음, 다음 코드를 콘텐츠 영역에 붙여넣으세요:

[inline-code-attrs-start title = 'DropInBlog FastComments 스마트 스니펫'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    window.fcConfigs = [{
        target: '#fastcomments-widget',
        tenantId: 'demo'
    }];
</script>
[inline-code-end]

FastComments에 로그인한 상태에서는 스니펫의 `demo` 자리에 여러분의 테넌트 ID가 포함됩니다. 여전히 `tenantId: 'demo'`로 표시된다면, 로그인 후 이 페이지를 새로고침하거나 `demo`를 여러분의 테넌트 ID로 교체하세요.

오른쪽의 `Snippet Name` 아래에 `FastComments`와 같은 이름을 입력하세요. 이 이름은 DropInBlog 내에서만 표시됩니다. `Active` 스위치는 켜진 상태로 두세요.

<div class="screenshot white-bg">
    <div class="title">스니펫 편집기의 FastComments 코드</div>
    <img class="screenshot-image" src="/images/installation-guides/dropinblog-step-2-paste-code.png" alt="DropInBlog 스마트 스니펫 편집기의 Code View에 붙여넣어진 FastComments 코드" />
</div>

스니펫이 저장되면 편집기가 코드를 다시 포맷하고 `<div>` 내부에 `<br>`을 추가합니다. 이는 댓글 영역에 영향을 주지 않습니다.
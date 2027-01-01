1. 지식 베이스 포털에서 `Settings` > `Knowledge base site`로 이동합니다.
2. 왼쪽 탐색 창에서 `Site customization`을 열고 `Custom CSS & JavaScript`를 클릭합니다.
3. `JavaScript` 탭을 선택합니다.
4. 다음 코드를 붙여넣습니다. 에디터에 이미 코드가 있다면 기존 코드 뒤에 붙여넣습니다.

[inline-code-attrs-start title = 'Document360 FastComments JavaScript'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
(function () {
    var TENANT_ID = 'demo';
    // 지식 베이스 기본 언어의 언어 코드입니다.
    var DEFAULT_LANGUAGE = 'en';

    var container = null;
    var instance = null;
    var currentPath = null;

    // 특정 아티클에서 댓글을 숨기려면 false를 반환하세요.
    function shouldShowComments(path) {
        return true;
    }

    function render() {
        var main = document.getElementById('main-content');
        // 아티클 페이지에만 d360-article-content 요소가 존재합니다.
        if (!window.FastCommentsUI || !main || !document.querySelector('d360-article-content')) {
            return;
        }

        var path = window.location.pathname
            .replace('/' + DEFAULT_LANGUAGE + '/', '/')
            .replace(/\/+$/, '');
        if (path === currentPath && container && container.isConnected) {
            return;
        }

        if (instance) {
            instance.destroy();
            instance = null;
        }
        if (container) {
            container.remove();
            container = null;
        }
        currentPath = path;

        if (!shouldShowComments(path)) {
            return;
        }

        container = document.createElement('div');
        main.appendChild(container);
        instance = window.FastCommentsUI(container, {
            tenantId: TENANT_ID,
            urlId: path,
            url: window.location.origin + window.location.pathname
        });
    }

    window.addEventListener('articleload', render);

    var script = document.createElement('script');
    script.src = 'https://cdn.fastcomments.com/js/embed-v2.min.js';
    script.onload = render;
    document.head.appendChild(script);
})();
[inline-code-end]

5. `demo`를 여러분의 테넌트 ID로 교체합니다. 테넌트 ID는 [FastComments 계정의 코드 스니펫](https://fastcomments.com/auth/my-account/get-acct-code)에서 확인할 수 있습니다.
6. 지식 베이스의 기본 언어가 영어가 아니라면 `en`을 해당 언어 코드로 교체합니다.
7. `Save`를 클릭합니다.

`JavaScript` 탭은 JavaScript만 허용합니다. 코드 주위에 `<script>` 태그를 추가하지 마세요.

FastComments 계정이 EU 리전에 있다면 `https://cdn-eu.fastcomments.com/js/embed-v2.min.js`에서 스크립트를 로드하고, `window.FastCommentsUI`에 전달하는 객체에 `region: 'eu'`를 추가하세요.

이 코드의 동작 방식은 다음과 같습니다:

- FastComments 스크립트는 한 번만 로드됩니다. Document360은 아티클 콘텐츠가 업데이트될 때마다 `articleload` 이벤트를 발생시키며, 각 이벤트마다 `render`가 실행됩니다.
- 독자가 다른 아티클을 열면 이전 위젯이 `destroy()`로 제거되고 새 아티클을 위한 새 위젯이 생성됩니다.
- 위젯은 메인 콘텐츠 영역의 끝, 즉 아티클, 피드백 프롬프트, 관련 아티클 아래에 배치됩니다.
- 홈 페이지에는 아티클이 없으므로 위젯이 나타나지 않습니다.

요소 ID `main-content`와 요소 이름 `d360-article-content`는 Document360 사이트의 마크업에서 가져온 것으로, Document360 문서에는 설명되어 있지 않습니다. Document360 업데이트 후 위젯이 더 이상 나타나지 않으면 아티클 페이지에서 두 요소가 여전히 존재하는지 확인하세요.
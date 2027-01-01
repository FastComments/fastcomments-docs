다음 코드를 `docs/javascripts/fastcomments.js`에 복사하세요:

[inline-code-attrs-start title = 'docs/javascripts/fastcomments.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
(function () {
    var element = null;
    var config = null;
    var instance = null;
    var scriptAdded = false;

    function isDark() {
        return document.body.getAttribute('data-md-color-scheme') === 'slate';
    }

    function render() {
        var nextElement = document.getElementById('fastcomments-widget');
        if (nextElement === element) {
            return;
        }
        if (instance) {
            instance.destroy();
            instance = null;
        }
        element = nextElement;
        if (!element) {
            return;
        }
        var page = JSON.parse(element.getAttribute('data-page'));
        config = {
            tenantId: 'demo',
            urlId: page.urlId,
            pageTitle: page.pageTitle,
            hasDarkBackground: isDark()
        };
        if (page.url) {
            config.url = page.url;
        }
        instance = window.FastCommentsUI(element, config);
    }

    function onPageReady() {
        if (window.FastCommentsUI) {
            render();
            return;
        }
        if (scriptAdded || !document.getElementById('fastcomments-widget')) {
            return;
        }
        scriptAdded = true;
        var script = document.createElement('script');
        script.src = 'https://cdn.fastcomments.com/js/embed-v2.min.js';
        script.onload = render;
        document.body.appendChild(script);
    }

    new MutationObserver(function () {
        if (!instance || config.hasDarkBackground === isDark()) {
            return;
        }
        config.hasDarkBackground = isDark();
        instance = instance.update(config);
    }).observe(document.body, {
        attributes: true,
        attributeFilter: ['data-md-color-scheme']
    });

    if (window.document$) {
        window.document$.subscribe(onPageReady);
    } else if (document.readyState === 'loading') {
        document.addEventListener('DOMContentLoaded', onPageReady);
    } else {
        onPageReady();
    }
})();
[inline-code-end]

`demo`를 여러분의 테넌트 ID로 교체하세요. 테넌트 ID는 [FastComments 계정의 코드 스니펫](https://fastcomments.com/auth/my-account/get-acct-code)에서 확인할 수 있습니다.

계정이 EU 리전에 있는 경우, 스크립트 주소를 `https://cdn-eu.fastcomments.com/js/embed-v2.min.js`로 변경하고 `config` 객체에 `region: 'eu'`를 추가하세요.

#### 즉시 로딩

`navigation.instant` 기능이 활성화되면 Material for MkDocs는 페이지를 다시 로드하지 않고 페이지 콘텐츠를 교체하며, 교체된 콘텐츠 내부의 스크립트를 다시 실행합니다. FastComments 코드는 교체되는 콘텐츠 외부의 별도 파일에 있으므로 즉시 내비게이션이 이 코드를 다시 실행하지 않습니다.

Material for MkDocs는 첫 페이지 로드 후와 즉시 내비게이션마다 이벤트를 발생시키는 `document$` observable을 제공합니다. 각 이벤트마다 이 코드는 이전 페이지의 위젯을 제거하고 새 페이지의 위젯을 생성합니다. `embed-v2.min.js`는 댓글이 활성화된 첫 페이지에서 한 번만 로드됩니다. `document$`를 사용할 수 없는 경우, 페이지가 로드된 후 코드가 실행됩니다.

#### 다크 모드

Material for MkDocs는 활성 색 구성표를 `<body>` 요소의 `data-md-color-scheme` 속성에 저장합니다. 이 코드는 이 속성에서 `hasDarkBackground` 값을 설정하고, 방문자가 팔레트 토글을 사용하면 위젯을 업데이트합니다.

`slate`는 테마의 다크 색 구성표입니다. 사이트에서 사용자 지정 다크 구성표를 사용하는 경우, `isDark` 함수의 `slate`를 해당 구성표의 이름으로 교체하세요.
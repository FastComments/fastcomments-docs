다음 코드를 `scripts/fastcomments.js`에 복사하세요:

[inline-code-attrs-start title = 'Hexo FastComments 스크립트'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo.extend.injector.register('body_end', `
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        var container = document.createElement('div');
        container.id = 'fastcomments-widget';
        var article = document.querySelector('article');
        if (article) {
            article.insertAdjacentElement('afterend', container);
        } else {
            document.body.appendChild(container);
        }
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: window.location.pathname
        });
    })();
</script>
`, 'post');
[inline-code-end]

FastComments에 로그인되어 있다면, 위 스니펫에 여러분의 테넌트 ID가 포함되어 있습니다. 그렇지 않다면 `demo`를 여러분의 테넌트 ID로 교체하세요.

이 스크립트는 다음과 같이 동작합니다:

- `hexo.extend.injector.register`는 생성된 각 페이지의 닫는 `</body>` 태그 앞에 HTML을 삽입합니다.
- 세 번째 인수인 `post`는 삽입을 포스트 페이지로 제한합니다. 포스트 페이지란 Hexo의 `is_post()` 헬퍼가 `true`인 페이지를 말합니다. 홈, 아카이브, 카테고리, 태그, 독립 페이지에는 위젯이 삽입되지 않습니다. front-matter에서 다른 `layout`을 설정한 포스트는 `post` 대신 해당 레이아웃 이름으로 매칭됩니다.
- 위젯 컨테이너는 페이지에서 첫 번째 `<article>` 요소 뒤에 배치됩니다. 테마가 `<article>` 요소를 사용하지 않는 경우, 컨테이너는 페이지 본문 끝에 추가됩니다.
- `urlId`는 포스트의 경로로 설정됩니다. 예를 들어 `/2026/01/15/hello-world/`와 같습니다. 포스트의 댓글 스레드는 이 경로로 식별되므로, 로컬 미리보기 서버와 배포된 사이트에서 동일한 스레드가 로드됩니다. 나중에 `_config.yml`에서 `permalink` 또는 `root` 설정을 변경하면 경로가 바뀌어 기존 스레드가 더 이상 해당 포스트와 매칭되지 않습니다.

삽입된 값은 Hexo가 시작될 때 한 번 생성되므로, 코드는 `page.path` 같은 템플릿 변수를 사용하는 대신 브라우저에서 `window.location.pathname`으로 페이지 경로를 읽습니다.
다음 코드를 `Custom Code` 팝업에 복사하세요:

[inline-code-attrs-start title = 'FastComments Teachable 강의 스니펫'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
        // 각 강의마다 다른 값을 사용하세요.
        var LESSON_ID = 'my-course-lesson-1';

        function tryLoad() {
            var container = document.getElementById('fastcomments-widget');
            if (!container || !window.FastCommentsUI) {
                return setTimeout(tryLoad, 500);
            }
            if (container.fastCommentsSetup) {
                return;
            }
            var pageUrl = window.location.href;
            var pageTitle = document.title;
            try {
                pageUrl = window.top.location.href;
                pageTitle = window.top.document.title;
            } catch (e) {
                // 교차 출처 프레임은 부모 페이지를 읽을 수 없으므로 프레임의 값을 유지합니다.
            }
            window.FastCommentsUI(container, {
                tenantId: 'demo',
                urlId: LESSON_ID,
                url: pageUrl,
                pageTitle: pageTitle
            });
            container.fastCommentsSetup = true;
        }

        tryLoad();
    })();
</script>
[inline-code-end]

스니펫에 `tenantId: 'demo'`가 포함되어 있다면 FastComments에 로그인하지 않은 상태입니다. 로그인한 후 스니펫을 다시 복사하거나, `demo`를 본인의 테넌트 ID로 교체하세요.

### 강의 ID 설정하기

`my-course-lesson-1`을 강의 고유의 값으로 변경하세요. 예를 들어 강의 이름 뒤에 강의 번호를 붙이는 방식이 있습니다. 동일한 값을 사용하는 강의는 동일한 댓글 스레드를 표시합니다.

이 스니펫은 페이지 주소에서 파생하는 대신 `urlId`를 명시적으로 설정합니다. 이를 통해 Teachable이 Custom Code 블록을 강의 페이지에 직접 렌더링하든 프레임 안에 렌더링하든 각 강의의 댓글 스레드가 분리되어 유지됩니다. 알림 이메일 및 관리 도구에서 댓글을 강의로 연결하는 데 사용되는 `url`과 `pageTitle` 값은 브라우저가 허용하는 경우 강의 페이지에서 읽어옵니다.

코드를 붙여넣은 후 `Save`를 클릭하세요.
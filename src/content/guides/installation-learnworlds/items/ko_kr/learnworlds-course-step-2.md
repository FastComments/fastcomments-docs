다음 스니펫을 복사하세요. `tenantId`가 `demo`인 경우, FastComments 계정에 로그인한 후 이 페이지를 새로고침하여 스니펫에 귀하의 테넌트 ID가 포함되도록 하세요.

[inline-code-attrs-start title = 'FastComments LearnWorlds 강의 스니펫'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
        // Embed 활동마다 이 값을 변경하세요. 각 값은 별도의 댓글 스레드입니다.
        var threadId = 'my-course-activity-1';

        function getPageWindow() {
            try {
                if (window.top.location.href) {
                    return window.top;
                }
            } catch (e) {}
            return window;
        }

        function tryLoad() {
            var container = document.getElementById('fastcomments-widget');
            if (!container || !window.FastCommentsUI) {
                return setTimeout(tryLoad, 500);
            }
            if (container.fastCommentsSetup) {
                return;
            }
            var pageWindow = getPageWindow();
            window.FastCommentsUI(container, {
                tenantId: 'demo',
                urlId: threadId,
                url: pageWindow.location.href,
                pageTitle: pageWindow.document.title
            });
            container.fastCommentsSetup = true;
        }

        tryLoad();
    })();
</script>
[inline-code-end]

붙여넣기 전에 `threadId` 값을 변경하세요. `threadId` 값은 위젯에 `urlId`로 전달되며, 이는 댓글 스레드를 식별합니다. 예를 들어 `intro-course-lesson-1`처럼 Embed 활동마다 다른 값을 사용하세요. 같은 값을 가진 두 활동은 동일한 댓글을 표시합니다. 자세한 내용은 [URL ID](/guide-customizations-and-configuration.html#url-id)를 참조하세요.

스니펫을 Embed 학습 활동의 코드 필드에 붙여넣고 `Save`를 클릭하세요.

스니펫은 가능한 경우 최상위 브라우저 창에서 페이지 주소와 제목을 읽고, 그렇지 않은 경우 자체 창에서 읽습니다. 이 값들은 각 댓글과 함께 저장되며, 알림 및 검수 대시보드의 링크에 사용됩니다.
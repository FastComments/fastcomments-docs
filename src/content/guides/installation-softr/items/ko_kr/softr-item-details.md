이 단계는 Softr Classic 앱에 적용됩니다.

Item Details 블록은 모든 레코드를 같은 페이지에 표시합니다. 레코드는 URL로 선택됩니다. 예: `https://yourapp.softr.app/item-details?recordId=XXXXX`. 해당 페이지의 하나의 Custom Code 블록이 모든 레코드를 처리하며, 코드는 레코드 ID를 사용하여 댓글 스레드를 식별합니다.

1. Softr Studio에서 Item Details 블록이 포함된 페이지를 엽니다.
2. Item Details 블록 아래에 블록을 추가하고 `Static`을 선택한 다음 `Custom code`를 선택합니다.
3. 블록 설정을 열고 다음 코드를 붙여넣습니다:

[inline-code-attrs-start title = 'FastComments Softr Item Details 코드'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function () {
        var recordId = new URLSearchParams(window.location.search).get('recordId');

        if (!recordId) {
            // Softr SEO URL은 /r/ 뒤에 레코드 ID로 끝납니다.
            var match = window.location.pathname.match(/\/r\/([^\/]+)\/?$/);
            recordId = match ? match[1] : null;
        }

        // 레코드가 없으면 표시할 스레드가 없습니다.
        if (!recordId) {
            return;
        }

        window.fcConfigs = [{
            tenantId: 'demo',
            urlId: 'softr-record-' + recordId,
            url: window.location.href,
            pageTitle: document.title
        }];
    })();
</script>
[inline-code-end]

`demo`를 [계정 코드 페이지](https://fastcomments.com/auth/my-account/get-acct-code)에 표시된 테넌트 ID로 교체하세요.

앱을 게시한 다음 목록에서 두 개의 레코드를 엽니다. 각 레코드에는 자체 댓글 스레드가 있습니다.

#### 레코드 URL

Softr은 레코드에 대해 두 가지 URL 형식을 문서화합니다: `recordId` 쿼리 파라미터와 SEO 형식 `https://yourdomain.com/page-name/SEO-slug/r/recordID`입니다. 코드는 어느 형식에서든 레코드 ID를 읽어옵니다.

URL에 레코드 ID가 없으면 코드는 위젯을 렌더링하지 않습니다.

#### 여러 Item Details 페이지 사용하기

스레드는 페이지가 아닌 레코드 ID로 식별됩니다. 두 개의 Item Details 페이지가 동일한 레코드를 표시하면 두 페이지 모두 동일한 댓글을 표시합니다. 스레드를 분리하려면其中一个 페이지의 `softr-record-` 접두사를 변경하세요. 자세한 내용은 [URL ID](/guide-customizations-and-configuration.html#url-id)를 참조하세요.
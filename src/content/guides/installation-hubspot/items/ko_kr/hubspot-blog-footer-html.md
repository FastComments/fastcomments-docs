블로그 설정의 `Templates` 탭에는 `Header HTML`과 `Footer HTML` 섹션이 있습니다. HubSpot은 Footer HTML을 `standard_footer_includes` HubL 변수를 통해 출력하며, 페이지 및 블로그 템플릿은 이 변수를 닫는 `</body>` 태그 앞에 배치해야 합니다. 거기에 추가된 코드는 블로그 게시물 템플릿을 수정하지 않고도 모든 게시물에서 실행됩니다.

1. HubSpot 계정에서 상단 탐색 모음의 설정 아이콘을 클릭합니다.
2. 왼쪽 사이드바에서 `Content` > `Blog`로 이동합니다.
3. 계정에 블로그가 두 개 이상 있는 경우 `Current view` 드롭다운 메뉴에서 블로그를 선택합니다.
4. `Templates` 탭을 클릭합니다.
5. `Use custom header/footer HTML for blog posts`를 선택합니다. 이 옵션을 선택하지 않으면 Footer HTML이 블로그 목록 페이지에도 적용되어 해당 페이지에 자체 댓글 스레드가 표시됩니다.
6. 아래 스니펫을 블로그 게시물용 footer HTML에 붙여넣습니다.
7. 왼쪽 하단의 `Save`를 클릭합니다.

[inline-code-attrs-start title = 'HubSpot 블로그 Footer HTML 스니펫'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        // 위젯은 이 셀렉터와 일치하는 첫 번째 요소 뒤에 삽입됩니다.
        var afterSelector = 'article';

        var container = document.getElementById('fastcomments-widget');
        if (!container) {
            container = document.createElement('div');
            container.id = 'fastcomments-widget';
            var anchor = document.querySelector(afterSelector);
            if (anchor) {
                anchor.insertAdjacentElement('afterend', container);
            } else {
                (document.querySelector('main') || document.body).appendChild(container);
            }
        }

        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: window.location.pathname
        });
    })();
</script>
[inline-code-end]

`demo`를 여러분의 테넌트 ID로 교체하세요. 테넌트 ID는 [FastComments 계정의 코드 스니펫](https://fastcomments.com/auth/my-account/get-acct-code)에서 확인할 수 있습니다.

이 스크립트는 페이지에서 첫 번째 `<article>` 요소 뒤에 위젯을 배치합니다. 블로그 게시물 템플릿이 게시물을 `<article>` 요소로 감싸지 않는 경우, `afterSelector`를 게시물 본문 컨테이너처럼 댓글이 뒤따를 요소와 일치하는 CSS 셀렉터로 설정하세요. 일치하는 요소가 없으면 위젯은 `<main>` 요소의 끝에 추가되며, `<main>` 요소가 없으면 페이지 끝에 추가됩니다.

페이지에 `fastcomments-widget` ID를 가진 요소가 이미 존재하는 경우, 스크립트는 해당 요소에 위젯을 렌더링합니다.

`urlId`는 페이지 경로로 설정되므로 각 게시물은 자체 댓글 스레드를 가지며, 쿼리 매개변수나 다른 도메인은 별도의 스레드를 생성하지 않습니다. 게시물의 URL 슬러그를 변경하면 경로가 변경되어 해당 게시물에 대해 새로운 빈 스레드가 시작됩니다. [코딩된 블로그 게시물 템플릿](#hubspot-blog-post-template) 방식은 대신 게시물 ID로 스레드를 식별합니다.
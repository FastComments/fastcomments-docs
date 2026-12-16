방명록(Guestbook)은 방문자가 서명하는 단일 댓글 스레드가 있는 페이지입니다. Neocities에서는 FastComments 위젯이 포함된 별도의 HTML 파일입니다.

1. Neocities [대시보드](https://neocities.org/dashboard)에서 `New File`을 클릭합니다.
2. `guestbook.html`을 입력하고 `Create`를 클릭합니다.
3. `guestbook.html` 위에 마우스를 올리고 `Edit`을 클릭합니다.
4. 파일의 내용을 다음 페이지로 교체합니다.
5. `Save`를 클릭합니다.

[inline-code-attrs-start title = 'Neocities 방명록 페이지'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Guestbook</title>
</head>
<body>
    <h1>Guestbook</h1>
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: 'guestbook',
            defaultSortDirection: 'NF',
            showLiveRightAway: true
        });
    </script>
</body>
</html>
[inline-code-end]

이 페이지는 사이트의 `/guestbook` 경로에 게시됩니다. 다른 페이지에서 `<a href="/guestbook">Guestbook</a>`과 같은 방식으로 이 페이지에 링크를 걸어 주세요.

이 코드는 세 가지 옵션을 설정합니다:

- `urlId: 'guestbook'`은 스레드에 고정 식별자를 부여합니다. 파일 이름이 변경되거나 이동되더라도 항목은 방명록에 그대로 유지됩니다.
- `defaultSortDirection: 'NF'`는 최신 항목을 먼저 표시합니다.
- `showLiveRightAway: true`는 방문자가 서명할 때 새 항목을 페이지에 즉시 추가합니다. 이 옵션이 없으면 새 항목은 "Show 2 New Comments"와 같은 버튼 뒤에 보류됩니다. 자세한 내용은 [Show Live Comments Right Away](/guide-customizations-and-configuration.html#show-live-right-away)를 참조하세요.

기존 페이지에 방명록을 추가하려면 `<div>`와 두 개의 `<script>` 태그만 해당 페이지에 붙여넣으면 됩니다.

항목은 FastComments 대시보드의 [Moderate Comments](https://fastcomments.com/auth/my-account/moderate-comments) 페이지에서 관리할 수 있습니다. 새 항목을 승인될 때까지 보류하려면 [How Approvals Work](/guide-moderation.html#moderation-approvals)를 참조하세요.

[Modern Guestbook](https://fastcomments.com/modern-guestbook) 페이지에서는 FastComments 방명록이 제공하는 기능을 설명하고 다른 웹사이트 플랫폼용 동일한 코드를 보여줍니다.
留言簿是一个包含单一评论线程的页面，供访客签名。在 Neocities 上，它是一个独立的 HTML 文件，其中包含 FastComments 组件。

1. 在 Neocities [Dashboard](https://neocities.org/dashboard) 上，点击 `New File`。
2. 输入 `guestbook.html` 并点击 `Create`。
3. 将鼠标悬停在 `guestbook.html` 上并点击 `Edit`。
4. 将文件内容替换为以下页面。
5. 点击 `Save`。

[inline-code-attrs-start title = 'Neocities 留言簿页面'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

该页面发布在网站的 `/guestbook` 路径下。请从其他页面链接到它，例如使用 `<a href="/guestbook">Guestbook</a>`。

这段代码设置了三个选项：

- `urlId: 'guestbook'` 为评论线程提供一个固定标识符。即使文件被重命名或移动，留言仍会保留在留言簿中。
- `defaultSortDirection: 'NF'` 优先显示最新的留言。
- `showLiveRightAway: true` 会在访客签名时立即将新留言添加到页面上。如果没有此选项，新留言会被隐藏在诸如 "Show 2 New Comments" 之类的按钮后面。参见 [Show Live Comments Right Away](/guide-customizations-and-configuration.html#show-live-right-away)。

要将留言簿添加到现有页面，只需将 `<div>` 和两个 `<script>` 标签粘贴到该页面中即可。

留言通过 FastComments 控制面板的 [Moderate Comments](https://fastcomments.com/auth/my-account/moderate-comments) 页面进行管理。若要在新留言获得批准之前将其暂存，请参见 [How Approvals Work](/guide-moderation.html#moderation-approvals)。

[Modern Guestbook](https://fastcomments.com/modern-guestbook) 页面介绍了 FastComments 留言簿提供的功能，并展示了适用于其他网站平台的相同代码。
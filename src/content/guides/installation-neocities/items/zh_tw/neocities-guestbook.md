留言板是一個包含單一留言串的頁面，訪客可以在上面簽名。在 Neocities 上，它是一個獨立的 HTML 檔案，其中包含 FastComments 小工具。

1. 在 Neocities [Dashboard](https://neocities.org/dashboard) 上，點擊 `New File`。
2. 輸入 `guestbook.html` 並點擊 `Create`。
3. 將滑鼠懸停在 `guestbook.html` 上並點擊 `Edit`。
4. 將檔案內容替換為以下頁面。
5. 點擊 `Save`。

[inline-code-attrs-start title = 'Neocities 留言板頁面'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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
            defaultSortDirection: 'NF',
            showLiveRightAway: true
        });
    </script>
</body>
</html>
[inline-code-end]

該頁面會發佈在網站的 `/guestbook` 路徑上。可以從其他頁面連結到它，例如使用 `<a href="/guestbook">Guestbook</a>`。

此程式碼設定了兩個選項：

- `defaultSortDirection: 'NF'` 會優先顯示最新的留言。
- `showLiveRightAway: true` 會在訪客簽名時立即將新留言新增到頁面上。若沒有此選項，新留言會被隱藏在諸如「Show 2 New Comments」的按鈕後面。請參閱 [Show Live Comments Right Away](/guide-customizations-and-configuration.html#show-live-right-away)。

若要將留言板新增到現有頁面，只需將該 `<div>` 和兩個 `<script>` 標籤貼到該頁面即可。

留言可從 FastComments 儀表板的 [Moderate Comments](https://fastcomments.com/auth/my-account/moderate-comments) 頁面進行管理。若要將新留言保留至審核通過，請參閱 [How Approvals Work](/guide-moderation.html#moderation-approvals)。

[Modern Guestbook](https://fastcomments.com/modern-guestbook) 頁面說明了 FastComments 留言板所提供的功能，並展示了其他網站平台的相同程式碼。
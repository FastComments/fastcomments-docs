A guestbook is a page with a single comment thread that visitors sign. On Neocities it is a separate HTML file that contains the FastComments widget.

1. On the Neocities [Dashboard](https://neocities.org/dashboard), click `New File`.
2. Enter `guestbook.html` and click `Create`.
3. Hover over `guestbook.html` and click `Edit`.
4. Replace the contents of the file with the following page.
5. Click `Save`.

[inline-code-attrs-start title = 'Neocities Guestbook Page'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

The page is published at `/guestbook` on the site. Link to it from the other pages, for example with `<a href="/guestbook">Guestbook</a>`.

The code sets three options:

- `urlId: 'guestbook'` gives the thread a fixed identifier. The entries stay attached to the guestbook if the file is renamed or moved.
- `defaultSortDirection: 'NF'` shows the newest entries first.
- `showLiveRightAway: true` adds new entries to the page as visitors sign. Without it, new entries are held behind a button such as "Show 2 New Comments". See [Show Live Comments Right Away](/guide-customizations-and-configuration.html#show-live-right-away).

To add the guestbook to an existing page, paste only the `<div>` and the two `<script>` tags into that page.

Entries are managed from the [Moderate Comments](https://fastcomments.com/auth/my-account/moderate-comments) page of the FastComments dashboard. To hold new entries until they are approved, see [How Approvals Work](/guide-moderation.html#moderation-approvals).

The [Modern Guestbook](https://fastcomments.com/modern-guestbook) page describes what a FastComments guestbook provides and shows the same code for other website platforms.

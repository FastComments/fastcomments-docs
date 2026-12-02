In the theme HTML, find the closing `{/block:Posts}` tag. Tumblr renders everything between `{block:Posts}` and `{/block:Posts}` once for each post. Paste the following code directly before `{/block:Posts}`:

[inline-code-attrs-start title = 'Tumblr FastComments Code'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{block:PermalinkPage}
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{PostID}',
        url: {JSPermalink}
    });
</script>
{/block:PermalinkPage}
[inline-code-end]

When you are logged in to FastComments, the snippet contains your tenant ID in place of `demo`. If it still shows `tenantId: 'demo'`, log in and reload this page, or replace `demo` with your tenant ID.

To check the result, click `Update Preview`. When you are finished, click the back arrow, then click `Save`.

The code works as follows:

- `{block:PermalinkPage}` renders its contents only on post permalink pages, so the widget is not added to pages that list several posts.
- `{PostID}` is the numeric ID of the post and is used as the `urlId`. The comment thread stays attached to the post if its permalink changes.
- `{JSPermalink}` outputs the post's permalink as a JavaScript string, including the quotes. It is stored as the link to the post in notifications and moderation tools.

To position the widget elsewhere on the permalink page, move the code to another location inside the `{block:Posts}` block.

The `Templates` tab of the blog settings has `Header HTML` and `Footer HTML` sections. HubSpot outputs the Footer HTML through the `standard_footer_includes` HubL variable, which page and blog templates are required to place before the closing `</body>` tag. Code added there runs on every post without editing the blog post template.

1. In your HubSpot account, click the settings icon in the top navigation bar.
2. In the left sidebar, go to `Content` > `Blog`.
3. If the account has more than one blog, select the blog in the `Current view` dropdown menu.
4. Click the `Templates` tab.
5. Select `Use custom header/footer HTML for blog posts`. Without this option, the Footer HTML also applies to the blog listing page, which would then show a comment thread of its own.
6. Paste the snippet below into the footer HTML for blog posts.
7. Click `Save` in the bottom left.

[inline-code-attrs-start title = 'HubSpot Blog Footer HTML Snippet'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        // The widget is inserted after the first element matching this selector.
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

Replace `demo` with your tenant ID, which is shown in the [code snippet in your FastComments account](https://fastcomments.com/auth/my-account/get-acct-code).

The script places the widget after the first `<article>` element on the page. If your blog post template does not wrap the post in an `<article>` element, set `afterSelector` to a CSS selector that matches the element the comments should follow, such as the post body container. If no element matches, the widget is appended to the end of the `<main>` element, or to the end of the page when there is no `<main>` element.

If an element with the ID `fastcomments-widget` already exists on the page, the script renders the widget into that element instead.

`urlId` is set to the page path, so each post has its own comment thread, and query parameters or a different domain do not create a separate thread. Changing a post's URL slug changes its path, which starts a new, empty thread for that post. The [coded blog post template](#hubspot-blog-post-template) method identifies threads by post ID instead.

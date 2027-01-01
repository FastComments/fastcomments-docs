The same code is used in both builders, and on every page that should have comments:

[inline-code-attrs-start title = 'FastComments beehiiv Code'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div class="fastcomments-container">
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        (function () {
            if (window.fastCommentsTimer) {
                return;
            }

            var instance, renderedContainer, renderedPath;

            function render() {
                var container = document.getElementById('fastcomments-widget');
                var path = window.location.pathname;

                if (!container || !window.FastCommentsUI) {
                    return;
                }
                if (container === renderedContainer && path === renderedPath) {
                    return;
                }
                if (instance) {
                    instance.destroy();
                }

                renderedContainer = container;
                renderedPath = path;
                instance = window.FastCommentsUI(container, {
                    tenantId: 'demo',
                    urlId: path,
                    url: window.location.origin + path,
                    pageTitle: document.title
                });
            }

            window.fastCommentsTimer = setInterval(render, 500);
            render();
        })();
    </script>
</div>
[inline-code-end]

Replace `demo` with your tenant ID, which is shown on the [account code page](https://fastcomments.com/auth/my-account/get-acct-code).

#### Comment Threads

The code uses the page path, for example `/community`, as the `urlId` that identifies the comment thread. Query parameters are not part of the path. A reader who follows a link from an email with parameters such as `utm_source` sees the same thread as a reader who opens the page directly.

If the slug of a page changes, its path changes and a new thread is used.

If one FastComments account is used for several beehiiv websites, add a prefix that is different for each website, for example `urlId: 'my-newsletter' + path`. Otherwise pages with the same path on both websites share a thread. See [URL ID](/guide-customizations-and-configuration.html#url-id) for details.

#### Navigation Without a Page Load

beehiiv's documentation does not state whether a published website loads a new document for each page, or whether scripts run again when a visitor moves between pages. The code checks the page path twice per second. When the path changes, it removes the widget and loads the thread for the new path.

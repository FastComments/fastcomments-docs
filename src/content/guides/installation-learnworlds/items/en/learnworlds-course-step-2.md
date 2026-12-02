Copy the following snippet. If the `tenantId` is `demo`, sign in to your FastComments account and reload this page so the snippet contains your tenant ID.

[inline-code-attrs-start title = 'FastComments LearnWorlds Course Snippet'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
        // Change this value for every Embed activity. Each value is a separate comment thread.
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

Before pasting, change the `threadId` value. The `threadId` value is passed to the widget as `urlId`, which identifies the comment thread. Use a different value for every Embed activity, for example `intro-course-lesson-1`. Two activities with the same value show the same comments. See [URL ID](/guide-customizations-and-configuration.html#url-id) for details.

Paste the snippet into the code field of the Embed learning activity and click `Save`.

The snippet reads the page address and title from the top-level browser window when it can, and from its own window otherwise. These values are stored with each comment and used for links in notifications and the moderation dashboard.

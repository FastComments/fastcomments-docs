Copy the following code into the `Custom Code` popup:

[inline-code-attrs-start title = 'FastComments Teachable Lesson Snippet'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
        // Use a different value in each lesson.
        var LESSON_ID = 'my-course-lesson-1';

        function tryLoad() {
            var container = document.getElementById('fastcomments-widget');
            if (!container || !window.FastCommentsUI) {
                return setTimeout(tryLoad, 500);
            }
            if (container.fastCommentsSetup) {
                return;
            }
            var pageUrl = window.location.href;
            var pageTitle = document.title;
            try {
                pageUrl = window.top.location.href;
                pageTitle = window.top.document.title;
            } catch (e) {
                // A cross-origin frame cannot read the parent page; keep the frame's values.
            }
            window.FastCommentsUI(container, {
                tenantId: 'demo',
                urlId: LESSON_ID,
                url: pageUrl,
                pageTitle: pageTitle
            });
            container.fastCommentsSetup = true;
        }

        tryLoad();
    })();
</script>
[inline-code-end]

If the snippet contains `tenantId: 'demo'`, you are not signed in to FastComments. Sign in and copy the snippet again, or replace `demo` with your tenant ID.

### Setting the Lesson ID

Change `my-course-lesson-1` to a value that is unique to the lesson, such as the course name followed by the lesson number. Each lesson that uses the same value shows the same comment thread.

The snippet sets `urlId` explicitly instead of deriving it from the page address. This keeps each lesson's comment thread separate whether Teachable renders the Custom Code block directly in the lesson page or inside a frame. The `url` and `pageTitle` values, used to link comments in notification emails and moderation tools back to the lesson, are read from the lesson page when the browser allows it.

Once the code is pasted, click `Save`.

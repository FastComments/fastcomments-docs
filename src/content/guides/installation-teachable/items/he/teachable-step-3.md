העתיקו את הקוד הבא לחלון המוקפץ `Custom Code`:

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

אם קטע הקוד מכיל `tenantId: 'demo'`, הרי שאינכם מחוברים ל-FastComments. התחברו והעתיקו את קטע הקוד שוב, או החליפו את `demo` במזהה ה-tenant שלכם.

### הגדרת מזהה השיעור

שנו את `my-course-lesson-1` לערך ייחודי לשיעור, למשל שם הקורס ולאחריו מספר השיעור. כל שיעור שמשתמש באותו ערך יציג את אותו שרשור תגובות.

קטע הקוד מגדיר את `urlId` באופן מפורש במקום לגזור אותו מכתובת העמוד. כך שרשור התגובות של כל שיעור נשמר נפרד, בין אם Teachable מציג את בלוק ה-Custom Code ישירות בעמוד השיעור ובין אם בתוך מסגרת (frame). הערכים `url` ו-`pageTitle`, המשמשים לקישור תגובות במיילי התראות ובכלי הניהול חזרה לשיעור, נקראים מעמוד השיעור כאשר הדפדפן מאפשר זאת.

לאחר הדבקת הקוד, לחצו על `Save`.
העתיקו את קטע הקוד הבא. אם ה-`tenantId` הוא `demo`, התחברו לחשבון ה-FastComments שלכם וטענו מחדש את הדף הזה כך שקטע הקוד יכיל את מזהה הדייר שלכם.

[inline-code-attrs-start title = 'קטע קוד FastComments לקורס LearnWorlds'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

לפני ההדבקה, שנו את הערך של `threadId`. הערך של `threadId` מועבר לווידג'ט בתור `urlId`, המזהה את שרשור התגובות. השתמשו בערך שונה עבור כל פעילות Embed, למשל `intro-course-lesson-1`. שתי פעילויות עם אותו ערך יציגו את אותן תגובות. ראו [URL ID](/guide-customizations-and-configuration.html#url-id) לפרטים נוספים.

הדביקו את קטע הקוד לשדה הקוד של פעילות הלמידה מסוג Embed ולחצו על `Save`.

קטע הקוד קורא את כתובת הדף והכותרת מחלון הדפדפן העליון כשהדבר אפשרי, ומהחלון שלו עצמו אחרת. ערכים אלה נשמרים עם כל תגובה ומשמשים לקישורים בהתראות ובלוח הניהול למידור.
העתיקו את קטע הקוד הבא. אם ה-`tenantId` הוא `demo`, התחברו לחשבון ה-FastComments שלכם וטענו מחדש את הדף הזה כדי שקטע הקוד יכיל את מזהה הדייר שלכם.

[inline-code-attrs-start title = 'FastComments LearnWorlds Page Snippet'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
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
                urlId: pageWindow.location.pathname,
                url: pageWindow.location.href,
                pageTitle: pageWindow.document.title
            });
            container.fastCommentsSetup = true;
        }

        tryLoad();
    })();
</script>
[inline-code-end]

ואז:

1. הדביקו את קטע הקוד בתיבת ה-`Embeddable script` בטופס הצד.
2. לחצו על `Update`.
3. לחצו על `Save` כדי לשמור את הדף.

LearnWorlds מציג הטמעות רק לאחר עדכון הדף או בעת תצוגה מקדימה, ולכן ייתכן שאזור התגובות לא יופיע בעורך עד אז.

קטע הקוד משתמש בנתיב הדף כ-`urlId`, ולכן ניתן להדביק את אותו קטע קוד במספר דפים וכל דף יקבל שרשור תגובות משלו.
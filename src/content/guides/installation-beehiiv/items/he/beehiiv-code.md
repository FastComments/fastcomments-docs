אותו קוד משמש הן בשני ה-builders והן בכל עמוד שאמור לכלול תגובות:

[inline-code-attrs-start title = 'קוד FastComments עבור beehiiv'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

החליפו את `demo` במזהה ה-tenant שלכם, המוצג ב[עמוד קוד החשבון](https://fastcomments.com/auth/my-account/get-acct-code).

#### שרשורי תגובות

הקוד משתמש בנתיב העמוד, למשל `/community`, כ-`urlId` המזהה את שרשור התגובות. פרמטרים של שאילתה אינם חלק מהנתיב. קורא שעוקב לקישור ממייל עם פרמטרים כמו `utm_source` רואה את אותו שרשור כמו קורא שפותח את העמוד ישירות.

אם ה-slug של עמוד משתנה, הנתיב שלו משתנה ונעשה שימוש בשרשור חדש.

אם חשבון FastComments אחד משמש מספר אתרי beehiiv, הוסיפו קידומת שונה לכל אתר, למשל `urlId: 'my-newsletter' + path`. אחרת, עמודים עם אותו נתיב בשני האתרים יחלקו שרשור. ראו [URL ID](/guide-customizations-and-configuration.html#url-id) לפרטים.

#### ניווט ללא טעינת עמוד

התיעוד של beehiiv אינו מציין האם אתר מפורסם טוען מסמך חדש עבור כל עמוד, או האם סקריפטים רצים שוב כאשר מבקר עובר בין עמודים. הקוד בודק את נתיב העמוד פעמיים בשנייה. כאשר הנתיב משתנה, הוא מסיר את הווידג'ט וטוען את השרשור עבור הנתיב החדש.
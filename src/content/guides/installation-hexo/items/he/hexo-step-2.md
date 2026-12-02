העתיקו את הקוד הבא אל `scripts/fastcomments.js`:

[inline-code-attrs-start title = 'סקריפט Hexo FastComments'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo.extend.injector.register('body_end', `
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        var container = document.createElement('div');
        container.id = 'fastcomments-widget';
        var article = document.querySelector('article');
        if (article) {
            article.insertAdjacentElement('afterend', container);
        } else {
            document.body.appendChild(container);
        }
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: window.location.pathname
        });
    })();
</script>
`, 'post');
[inline-code-end]

אם אתם מחוברים ל-FastComments, קטע הקוד למעלה מכיל את מזהה ה-tenant שלכם. אחרת, החליפו את `demo` במזהה ה-tenant שלכם.

הסקריפט מתנהג כדלקמן:

- `hexo.extend.injector.register` מכניס את ה-HTML לפני תג הסגירה `</body>` של כל דף שנוצר.
- הארגומנט השלישי, `post`, מגביל את ההזרקה לדפי פוסטים בלבד, כלומר הדפים שבהם פונקציית העזר `is_post()` של Hexo מחזירה `true`. דפי הבית, ארכיון, קטגוריה, תג ודפים עצמאיים אינם מקבלים את הווידג'ט. פוסט שמגדיר `layout` אחר ב-front-matter שלו יזוהה לפי שם ה-layout הזה במקום `post`.
- מכל הווידג'ט ממוקם אחרי אלמנט `<article>` הראשון בדף. אם התבנית אינה משתמשת באלמנט `<article>`, המכל מתווסף בסוף גוף הדף.
- `urlId` מוגדר לנתיב של הפוסט, למשל `/2026/01/15/hello-world/`. שרשור התגובות של פוסט מזוהה לפי הנתיב הזה, ולכן אותו שרשור נטען גם בשרת התצוגה המקדימה המקומי וגם באתר הפרוס. אם תשנו בהמשך את הגדרות `permalink` או `root` ב-`_config.yml`, הנתיבים ישתנו ושרשורים קיימים לא ימופו עוד לפוסטים שלהם.

ערכים מוזרקים נוצרים פעם אחת כאשר Hexo מתחיל, ולכן הקוד קורא את נתיב הדף בדפדפן באמצעות `window.location.pathname` במקום להשתמש במשתני תבנית כמו `page.path`.
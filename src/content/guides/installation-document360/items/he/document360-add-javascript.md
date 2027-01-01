1. בפורטל בסיס הידע, עברו אל `Settings` > `Knowledge base site`.
2. בחלונית הניווט השמאלית, פתחו `Site customization` ולחצו על `Custom CSS & JavaScript`.
3. בחרו בכרטיסייה `JavaScript`.
4. הדביקו את הקוד הבא. אם העורך כבר מכיל קוד, הדביקו אותו אחרי הקוד הקיים.

[inline-code-attrs-start title = 'Document360 FastComments JavaScript'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
(function () {
    var TENANT_ID = 'demo';
    // קוד השפה של שפת ברירת המחדל של בסיס הידע שלכם.
    var DEFAULT_LANGUAGE = 'en';

    var container = null;
    var instance = null;
    var currentPath = null;

    // החזירו false כדי להסתיר תגובות במאמר.
    function shouldShowComments(path) {
        return true;
    }

    function render() {
        var main = document.getElementById('main-content');
        // רק דפי מאמרים מכילים אלמנט d360-article-content.
        if (!window.FastCommentsUI || !main || !document.querySelector('d360-article-content')) {
            return;
        }

        var path = window.location.pathname
            .replace('/' + DEFAULT_LANGUAGE + '/', '/')
            .replace(/\/+$/, '');
        if (path === currentPath && container && container.isConnected) {
            return;
        }

        if (instance) {
            instance.destroy();
            instance = null;
        }
        if (container) {
            container.remove();
            container = null;
        }
        currentPath = path;

        if (!shouldShowComments(path)) {
            return;
        }

        container = document.createElement('div');
        main.appendChild(container);
        instance = window.FastCommentsUI(container, {
            tenantId: TENANT_ID,
            urlId: path,
            url: window.location.origin + window.location.pathname
        });
    }

    window.addEventListener('articleload', render);

    var script = document.createElement('script');
    script.src = 'https://cdn.fastcomments.com/js/embed-v2.min.js';
    script.onload = render;
    document.head.appendChild(script);
})();
[inline-code-end]

5. החליפו את `demo` במזהה הדייר (tenant ID) שלכם, המוצג ב[קטע הקוד בחשבון ה-FastComments שלכם](https://fastcomments.com/auth/my-account/get-acct-code).
6. אם שפת ברירת המחדל של בסיס הידע שלכם אינה אנגלית, החליפו את `en` בקוד השפה שלה.
7. לחצו על `Save`.

הכרטיסייה `JavaScript` מקבלת JavaScript בלבד. אל תוסיפו תגי `<script>` סביב הקוד.

אם חשבון ה-FastComments שלכם נמצא באזור ה-EU, טענו את הסקריפט מ-`https://cdn-eu.fastcomments.com/js/embed-v2.min.js` והוסיפו `region: 'eu'` לאובייקט המועבר אל `window.FastCommentsUI`.

הקוד מתנהג כדלקמן:

- הסקריפט של FastComments נטען פעם אחת. Document360 מפעיל את האירוע `articleload` בכל פעם שתוכן המאמר מתעדכן, והפונקציה `render` רצה בכל אירוע.
- כאשר הקורא פותח מאמר אחר, הווידג'ט הקודם מוסר באמצעות `destroy()` ונוצר ווידג'ט חדש עבור המאמר החדש.
- הווידג'ט ממוקם בסוף אזור התוכן הראשי, מתחת למאמר, לבקשת המשוב ולמאמרים הקשורים.
- דף הבית אינו מכיל מאמר, ולכן הווידג'ט אינו מופיע בו.

מזהה האלמנט `main-content` ושם האלמנט `d360-article-content` מגיעים מה-markup של אתרי Document360 ואינם מתוארים בתיעוד של Document360. אם הווידג'ט מפסיק להופיע לאחר עדכון של Document360, בדקו ששניהם עדיין קיימים בדף מאמר.
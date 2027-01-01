העתיקו את הקוד הבא אל `docs/javascripts/fastcomments.js`:

[inline-code-attrs-start title = 'docs/javascripts/fastcomments.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
(function () {
    var element = null;
    var config = null;
    var instance = null;
    var scriptAdded = false;

    function isDark() {
        return document.body.getAttribute('data-md-color-scheme') === 'slate';
    }

    function render() {
        var nextElement = document.getElementById('fastcomments-widget');
        if (nextElement === element) {
            return;
        }
        if (instance) {
            instance.destroy();
            instance = null;
        }
        element = nextElement;
        if (!element) {
            return;
        }
        var page = JSON.parse(element.getAttribute('data-page'));
        config = {
            tenantId: 'demo',
            urlId: page.urlId,
            pageTitle: page.pageTitle,
            hasDarkBackground: isDark()
        };
        if (page.url) {
            config.url = page.url;
        }
        instance = window.FastCommentsUI(element, config);
    }

    function onPageReady() {
        if (window.FastCommentsUI) {
            render();
            return;
        }
        if (scriptAdded || !document.getElementById('fastcomments-widget')) {
            return;
        }
        scriptAdded = true;
        var script = document.createElement('script');
        script.src = 'https://cdn.fastcomments.com/js/embed-v2.min.js';
        script.onload = render;
        document.body.appendChild(script);
    }

    new MutationObserver(function () {
        if (!instance || config.hasDarkBackground === isDark()) {
            return;
        }
        config.hasDarkBackground = isDark();
        instance = instance.update(config);
    }).observe(document.body, {
        attributes: true,
        attributeFilter: ['data-md-color-scheme']
    });

    if (window.document$) {
        window.document$.subscribe(onPageReady);
    } else if (document.readyState === 'loading') {
        document.addEventListener('DOMContentLoaded', onPageReady);
    } else {
        onPageReady();
    }
})();
[inline-code-end]

החליפו את `demo` במזהה הדייר (tenant ID) שלכם, המוצג ב[קטע הקוד בחשבון ה-FastComments שלכם](https://fastcomments.com/auth/my-account/get-acct-code).

אם החשבון שלכם נמצא באזור ה-EU, שנו את כתובת הסקריפט ל-`https://cdn-eu.fastcomments.com/js/embed-v2.min.js` והוסיפו `region: 'eu'` לאובייקט `config`.

#### טעינה מיידית

כאשר התכונה `navigation.instant` מופעלת, Material for MkDocs מחליף את תוכן העמוד ללא טעינה מחדש של העמוד, ומריץ מחדש את הסקריפטים שבתוך התוכן המוחלף. קוד ה-FastComments נמצא בקובץ נפרד, מחוץ לתוכן המוחלף, כך שניווט מיידי לא מריץ אותו שוב.

Material for MkDocs מספק את ה-observable‏ `document$`, שמתריע לאחר הטעינה הראשונה של העמוד ולאחר כל ניווט מיידי. בכל אירוע, הקוד מסיר את הווידג'ט של העמוד הקודם ויוצר אחד עבור העמוד החדש. `embed-v2.min.js` נטען פעם אחת, בעמוד הראשון שבו תגובות מופעלות. אם `document$` אינו זמין, הקוד רץ כאשר העמוד נטען.

#### מצב כהה

Material for MkDocs שומר את ערכת הצבעים הפעילה בתכונה `data-md-color-scheme` של אלמנט `<body>`. הקוד מגדיר את `hasDarkBackground` מתוך תכונה זו ומעדכן את הווידג'ט כאשר מבקר משתמש במתג הפלטות.

`slate` הוא ערכת הצבעים הכהה של ערכת הנושא. אם האתר שלכם משתמש בערכת כהה מותאמת אישית, החליפו את `slate` בפונקציה `isDark` בשם של אותה ערכה.
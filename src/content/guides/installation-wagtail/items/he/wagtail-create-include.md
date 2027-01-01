צרו תבנית שמכילה רק את קוד הווידג'ט, כך שכמה סוגי עמודים יוכלו להשתמש בה. בפרויקט שנוצר עם `wagtail start mysite`, התבניות ברמת הפרויקט נמצאות ב-`mysite/templates/`. צרו את `mysite/templates/includes/fastcomments.html` עם התוכן הבא:

[inline-code-attrs-start title = 'includes/fastcomments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtailcore_tags %}
{% if not request.is_preview %}
    {% fullpageurl page as page_url %}
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: '{{ page.pk|stringformat:"s" }}',
            {% if page_url %}url: '{{ page_url|escapejs }}',{% endif %}
            pageTitle: '{{ page.title|escapejs }}'
        });
    </script>
{% endif %}
[inline-code-end]

החליפו את `demo` במזהה הטננט שלכם, המוצג ב[קטע הקוד בחשבון ה-FastComments שלכם](https://fastcomments.com/auth/my-account/get-acct-code).

אם חשבון ה-FastComments שלכם נמצא באזור ה-EU, טענו את הסקריפט מ-`https://cdn-eu.fastcomments.com/js/embed-v2.min.js` והוסיפו `region: 'eu'` לאובייקט ההגדרות.

#### ערכים בתבנית

- `page.pk` הוא המזהה של העמוד. הוא משמש כ-[urlId](/guide-customizations-and-configuration.html#url-id), המזהה את שרשור התגובות. השרשור נשאר מחובר לעמוד גם כאשר ה-slug שלו משתנה.
- `fullpageurl` מפיק את הכתובת המוחלטת של העמוד. FastComments משתמש בה במיילים של התראות ובקישורי פיקוח.
- `page.title` נשמר יחד עם השרשור לשימוש בכלי הפיקוח.

המסנן `stringformat:"s"` מפיק את המזהה ללא עיצוב מספרים. כאשר הגדרת `USE_THOUSAND_SEPARATOR` של Django מופעלת, `{{ page.pk }}` עשוי להופיע כ-`1,234`, מה שישנה את זהות השרשור. המסנן `escapejs` מבצע escaping למרכאות ולתווים אחרים כך שכותרת או כתובת לא יוכלו לשבור את מחרוזת ה-JavaScript.

#### שם המחשב של האתר

Wagtail בונה את הכתובת המוחלטת מה-`Hostname` וה-`Port` של רשומת האתר, הנערכים בממשק הניהול של Wagtail תחת `Settings` → `Sites`. פרויקט Wagtail חדש כולל רשות אתר עם שם המחשב `localhost`. הגדירו את שם המחשב לדומיין שלכם, והגדירו את הפורט ל-`443` אם האתר משתמש ב-HTTPS. עם כל פורט אחר, Wagtail מייצר כתובות שמתחילות ב-`http://`.

Wagtail לא מחזיר כתובת עבור עמוד שאינו שייך לאף רשומת אתר. התבנית משמיטה את `url` במקרה כזה.

#### תצוגות מקדימות

Wagtail מגדיר את `request.is_preview` כ-true כאשר עורך מציג תצוגה מקדימה של עמוד, והתבנית אינה מפיקה את הווידג'ט בתצוגות מקדימות. עמוד חדש שטרם נשמר אין לו עדיין מזהה, ולכן לתצוגה המקדימה שלו אין שרשור לטעון. השתמשו בעמוד המפורסם כדי לבדוק את הווידג'ט.
תבנית פוסט בבלוג מקודדת (קובץ תבנית המסומן עם `templateType: blog_post`) יכולה להציג את הווידג'ט באמצעות HubL. שיטה זו מגדירה את `urlId` למזהה הפוסט, אשר נשאר זהה גם כאשר ה-slug של כתובת ה-URL של הפוסט משתנה.

יצירה ועריכה של תבניות ב-design manager דורשת הרשאת Design tools ב-HubSpot.

1. בחשבון ה-HubSpot שלך, עבור אל `Content` > `Design Manager`. אם החשבון שלך מציג תפריט `More`, עבור אל `More` > `Content` > `Design Manager`.
2. ב-finder, לחץ על תבנית הפוסט בבלוג המשמשת את הבלוג שלך. התבנית תוצג בעורך הקוד.
3. מצא את הבלוק שמציג את מודול התגובות של HubSpot. בערכת העיצוב boilerplate של HubSpot הוא נראה כך:

[inline-code-attrs-start title = 'מודול התגובות של HubSpot בתבנית פוסט בבלוג'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if group.allow_comments %}
  <div class="blog-comments">
    {% module "blog_comments"
      path="@hubspot/blog_comments",
      label="Blog comments"
    %}
  </div>
{% endif %}
[inline-code-end]

4. החלף בלוק זה בקטע הקוד למטה. אם לתבנית אין בלוק תגובות, הוסף את קטע הקוד אחרי האלמנט שמציג את `content.post_body`.

[inline-code-attrs-start title = 'קטע קוד לתבנית פוסט בבלוג של HubSpot'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{{ content.id }}',
        url: '{{ content.absolute_url|escape_js }}',
        pageTitle: '{{ content.name|escape_js }}'
    });
</script>
[inline-code-end]

5. השתמש בתפריט הנפתח `Preview` כדי לבדוק את התבנית, ואז לחץ על `Publish changes`.

החלף את `demo` במזהה ה-tenant שלך, המוצג ב-[קטע הקוד בחשבון ה-FastComments שלך](https://fastcomments.com/auth/my-account/get-acct-code).

קטע הקוד משתמש במשתני ה-HubL הבאים:

- `content.id`: המזהה הייחודי של הפוסט בבלוג. הוא משמש כ-[urlId](/guide-customizations-and-configuration.html#url-id), כך שלכל פוסט יש שרשור משלו.
- `content.absolute_url`: כתובת ה-URL המלאה של הפוסט. FastComments משתמש בה כדי לקשר לפוסט מתוך מיילי ההתראות ודף הניהול (moderation).
- `content.name`: כותרת הפוסט, הנשמרת יחד עם השרשור לשימוש בכלי הניהול.

המסנן `escape_js` מבצע escaping לערכים כך שמרכאות בכותרת או בכתובת URL לא ישברו את מחרוזת ה-JavaScript.

אם תבנית הפוסט בבלוג שייכת לערכת עיצוב שלא ניתן לערוך ישירות, כגון ערכת עיצוב שהותקנה מה-marketplace של HubSpot, ה-[תיעוד של child themes ב-HubSpot](https://developers.hubspot.com/docs/cms/start-building/building-blocks/themes/child-themes) מסביר כיצד ליצור child theme ולעקוף את התבניות של ערכת העיצוב ההורה. מספר ה-child themes שחשבון יכול להחזיק תלוי במנוי ה-HubSpot שלו.
הכרטיסייה `Templates` בהגדרות הבלוג מכילה את הסעיפים `Header HTML` ו-`Footer HTML`. HubSpot מפיק את ה-Footer HTML דרך משתנה ה-HubL `standard_footer_includes`, שתבניות עמוד ותבניות בלוג נדרשות למקם לפני תג הסגירה `</body>`. קוד שנוסף שם פועל בכל פוסט ללא צורך בעריכת תבנית הפוסט בבלוג.

1. בחשבון ה-HubSpot שלך, לחץ על סמל ההגדרות בסרגל הניווט העליון.
2. בסרגל הצד השמאלי, עבור אל `Content` > `Blog`.
3. אם לחשבון יש יותר מבלוג אחד, בחר את הבלוג בתפריט הנפתח `Current view`.
4. לחץ על הכרטיסייה `Templates`.
5. בחר באפשרות `Use custom header/footer HTML for blog posts`. ללא אפשרות זו, ה-Footer HTML חל גם על עמוד רשימת הפוסטים בבלוג, שאז יוצג בו שרשור תגובות משלו.
6. הדבק את קטע הקוד למטה ב-HTML של הפוטר עבור פוסטים בבלוג.
7. לחץ על `Save` בפינה השמאלית התחתונה.

[inline-code-attrs-start title = 'קטע קוד HTML לפוטר בבלוג HubSpot'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        // The widget is inserted after the first element matching this selector.
        var afterSelector = 'article';

        var container = document.getElementById('fastcomments-widget');
        if (!container) {
            container = document.createElement('div');
            container.id = 'fastcomments-widget';
            var anchor = document.querySelector(afterSelector);
            if (anchor) {
                anchor.insertAdjacentElement('afterend', container);
            } else {
                (document.querySelector('main') || document.body).appendChild(container);
            }
        }

        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: window.location.pathname
        });
    })();
</script>
[inline-code-end]

החלף את `demo` במזהה הדייר (tenant ID) שלך, המוצג ב-[קטע הקוד בחשבון ה-FastComments שלך](https://fastcomments.com/auth/my-account/get-acct-code).

הסקריפט מציב את הווידג'ט אחרי אלמנט ה-`<article>` הראשון בעמוד. אם תבנית הפוסט בבלוג שלך אינה עוטפת את הפוסט באלמנט `<article>`, הגדר את `afterSelector` לסלקטור CSS שתואם לאלמנט שאחריו התגובות אמורות להופיע, כגון מיכל גוף הפוסט. אם אף אלמנט אינו תואם, הווידג'ט מתווסף לסוף אלמנט ה-`<main>`, או לסוף העמוד כאשר אין אלמנט `<main>`.

אם קיים כבר אלמנט עם המזהה `fastcomments-widget` בעמוד, הסקריפט מציג את הווידג'ט בתוך אלמנט זה במקום זאת.

ה-`urlId` מוגדר לנתיב העמוד, כך שלכל פוסט יש שרשור תגובות משלו, ופרמטרי שאילתה או דומיין שונה אינם יוצרים שרשור נפרד. שינוי ה-slug של כתובת ה-URL של פוסט משנה את הנתיב שלו, מה שמתחיל שרשור חדש וריק עבור אותו פוסט. שיטת [תבנית הפוסט המקודדת בבלוג](#hubspot-blog-post-template) מזהה שרשורים לפי מזהה הפוסט במקום זאת.
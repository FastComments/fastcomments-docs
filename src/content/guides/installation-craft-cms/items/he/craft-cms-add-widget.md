פתחו את תבנית ה-entry והוסיפו את הקוד הבא במקום שבו התגובות אמורות להופיע, בדרך כלל אחרי גוף ה-entry.

[inline-code-attrs-start title = 'קטע קוד לתבנית Entry ב-Craft CMS'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{{ entry.id }}',
        url: '{{ entry.url|e('js') }}',
        pageTitle: '{{ entry.title|e('js') }}'
    });
</script>
[inline-code-end]

החליפו את `demo` במזהה ה-tenant שלכם, המוצג ב-[קטע הקוד בחשבון ה-FastComments שלכם](https://fastcomments.com/auth/my-account/get-acct-code).

אם התבנית מרחיבה layout באמצעות `{% extends %}`, מקמו את הקוד בתוך ה-`{% block %}` שמפיק את תוכן העמוד. Twig אינו מאפשר לתבנית שמרחיבה תבנית אחרת להפיק תוכן מחוץ ל-blocks.

קטע הקוד משתמש במאפייני ה-entry הבאים:

- `entry.id`: מזהה ה-element של ה-entry. הוא משמש כ-[urlId](/guide-customizations-and-configuration.html#url-id), כך שה-thread נשאר מחובר ל-entry גם כאשר ה-slug שלו או ה-`Entry URI Format` של ה-section משתנים.
- `entry.url`: ה-URL המלא של ה-entry. FastComments משתמש בו כדי לקשר ל-entry ממיילי ההתראות ומעמוד ה-moderation.
- `entry.title`: כותרת ה-entry, הנשמרת עם ה-thread לשימוש בכלי ה-moderation.

המסנן `e('js')` מבצע escaping לערכים כך שמרכאות בכותרת או ב-URL לא ישברו את מחרוזת ה-JavaScript.

שמרו את התבנית וטענו entry מה-section. ווידג'ט התגובות יופיע במקום שבו נוסף הקוד.
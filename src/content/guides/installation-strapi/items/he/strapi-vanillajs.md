Frontend שאינו משתמש ב-React, כגון Astro, Nuxt או תבניות המרונדרות בצד השרת, יכול לטעון את הווידג'ט באמצעות הסקריפט של FastComments. התבנית שמרנדרת את הרשומה כותבת את ה-`documentId` של הרשומה לתוך מאפיין `data-entry-id`, והסקריפט מעביר אותו לווידג'ט כ-`urlId`:

[inline-code-attrs-start title = 'קוד FastComments עבור Strapi'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget" data-entry-id="ENTRY_DOCUMENT_ID"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        var container = document.getElementById('fastcomments-widget');
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: container.getAttribute('data-entry-id'),
            url: window.location.origin + window.location.pathname
        });
    })();
</script>
[inline-code-end]

אם אתם מחוברים ל-FastComments, קטע הקוד לעיל מכיל את מזהה ה-tenant שלכם. אחרת, החליפו את `demo` במזהה ה-tenant שלכם.

החליפו את `ENTRY_DOCUMENT_ID` בביטוי התבנית עבור ה-`documentId` של הרשומה. לדוגמה, ברכיב Astro המאפיין נכתב כ-`data-entry-id={article.documentId}`, ובתבנית Vue כ-`:data-entry-id="article.documentId"`.

אם חשבון ה-FastComments שלכם נמצא באזור ה-EU, טענו את הסקריפט מ-`https://cdn-eu.fastcomments.com/js/embed-v2.min.js` והוסיפו `region: 'eu'` לאובייקט שמועבר ל-`window.FastCommentsUI`.

FastComments מספקת גם ספריות רכיבים עבור פריימוורקים נוספים, כולל [Astro](/guide-lib-astro.html), [Vue](/guide-lib-vue-next.html) ו-[Svelte](/guide-lib-svelte.html). עם ספריות אלו, העבירו את ה-`documentId` כאפשרות `urlId` של ווידג'ט התגובות.
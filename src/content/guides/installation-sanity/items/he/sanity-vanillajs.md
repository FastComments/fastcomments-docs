Frontend שאינו משתמש ב-React, כמו Astro, Nuxt או תבניות המרונדרות בצד השרת, יכול לטעון את הווידג'ט באמצעות הסקריפט של FastComments. התבנית שמרנדרת את הפוסט כותבת את ה-`_id` של המסמך לתוך מאפיין `data-document-id`, והסקריפט מעביר אותו לווידג'ט בתור `urlId`:

[inline-code-attrs-start title = 'Sanity FastComments Code'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget" data-document-id="SANITY_DOCUMENT_ID"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        var container = document.getElementById('fastcomments-widget');
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: container.getAttribute('data-document-id'),
            url: window.location.origin + window.location.pathname
        });
    })();
</script>
[inline-code-end]

אם אתם מחוברים ל-FastComments, קטע הקוד למעלה מכיל את מזהה ה-tenant שלכם. אחרת, החליפו את `demo` במזהה ה-tenant שלכם.

החליפו את `SANITY_DOCUMENT_ID` בביטוי התבנית עבור ה-`_id` המפורסם של המסמך. לדוגמה, ברכיב Astro המאפיין נכתב כ-`data-document-id={post._id}`, ובתבנית Vue כ-`:data-document-id="post._id"`.

אם חשבון ה-FastComments שלכם נמצא באזור ה-EU, טענו את הסקריפט מ-`https://cdn-eu.fastcomments.com/js/embed-v2.min.js` והוסיפו `region: 'eu'` לאובייקט שמועבר ל-`window.FastCommentsUI`.

FastComments מספקת גם ספריות רכיבים עבור פריימוורקים נוספים, כולל [Astro](/guide-lib-astro.html), [Vue](/guide-lib-vue-next.html), ו-[Svelte](/guide-lib-svelte.html). עם הספריות הללו, העבירו את ה-`_id` בתור אפשרות `urlId` של ווידג'ט התגובות.
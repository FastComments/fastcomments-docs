ממשקים קדמיים (frontends) שמרנדרים HTML מתבנית, או שאינם משתמשים בספריית framework של FastComments, יכולים לטעון את הווידג'ט באמצעות הסקריפט FastComments VanillaJS. התבנית כותבת את `sys.id` של הרשומה לתוך מאפיין `data-entry-id` על מכל הווידג'ט, והסקריפט מעביר אותו לווידג'ט בתור `urlId`.

הוסיפו את הבא לתבנית שמרנדרת רשומה, במקום שבו התגובות אמורות להופיע. החליפו את `ENTRY_ID` בביטוי התבנית שמפיק את `sys.id` של הרשומה.

[inline-code-attrs-start title = 'קוד Contentful FastComments'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget" data-entry-id="ENTRY_ID"></div>
<script>
    (function () {
        var container = document.getElementById('fastcomments-widget');
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: container.getAttribute('data-entry-id')
        });
    })();
</script>
[inline-code-end]

אם אתם מחוברים ל-FastComments, קטע הקוד למעלה מכיל את מזהה ה-tenant שלכם. אחרת, החליפו את `demo` במזהה ה-tenant שלכם.

עבור חשבונות באזור ה-EU, טענו את הסקריפט מ-`https://cdn-eu.fastcomments.com/js/embed-v2.min.js` והוסיפו `region: 'eu'` לאובייקט התצורה.

באפליקציית עמוד בודד (SPA) שמביאה רשומות בדפדפן באמצעות הספרייה `contentful`, העבירו את `entry.sys.id` ישירות ל-`urlId` במקום לקרוא אותו ממאפיין.

ל-FastComments יש גם ספריות ל-frameworks קדמיים אחרים. כל אחת מהן מקבלת אפשרות `urlId` שמקבלת את מזהה הרשומה באותו אופן:

- [Astro](/guide-lib-astro.html)
- [Vue](/guide-lib-vue-next.html)
- [React](/guide-lib-react.html)
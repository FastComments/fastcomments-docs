ממשקים קדמיים (frontends) שמציגים HTML מתבנית, או שאינם משתמשים בספריית פריימוורק של FastComments, יכולים לטעון את הווידג'ט באמצעות סקריפט ה-VanillaJS של FastComments. התבנית כותבת את ה-`uuid` של הסטורי לתוך מאפיין `data-story-uuid` על מכל הווידג'ט, והסקריפט מעביר אותו לווידג'ט בתור `urlId`.

הוסיפו את הבא לתבנית שמציגה סטורי, במקום שבו התגובות אמורות להופיע. החליפו את `STORY_UUID` בביטוי התבנית שמפיק את ה-`uuid` של הסטורי.

[inline-code-attrs-start title = 'קוד Storyblok FastComments'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget" data-story-uuid="STORY_UUID"></div>
<script>
    (function () {
        var container = document.getElementById('fastcomments-widget');
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: container.getAttribute('data-story-uuid')
        });
    })();
</script>
[inline-code-end]

אם אתם מחוברים ל-FastComments, קטע הקוד למעלה מכיל את מזהה ה-tenant שלכם. אחרת, החליפו את `demo` במזהה ה-tenant שלכם.

עבור חשבונות באזור ה-EU, טענו את הסקריפט מ-`https://cdn-eu.fastcomments.com/js/embed-v2.min.js` והוסיפו `region: 'eu'` לאובייקט ההגדרות.

באפליקציית עמוד בודד (SPA) שמביאה סטוריז בדפדפן, העבירו את `story.uuid` ישירות ל-`urlId` במקום לקרוא אותו ממאפיין. `@storyblok/api-client` תומך בגרסאות הנוכחיות של Chrome, Edge, Firefox ו-Safari.

ל-FastComments יש גם ספריות לפריימוורקים קדמיים אחרים. כל אחת מהן מקבלת אפשרות `urlId` שמקבלת את ה-UUID של הסטורי באותו אופן:

- [Astro](/guide-lib-astro.html)
- [Vue](/guide-lib-vue-next.html)
- [React](/guide-lib-react.html)
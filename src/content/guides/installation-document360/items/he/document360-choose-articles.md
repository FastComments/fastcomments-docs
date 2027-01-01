קוד JavaScript חל על הפרויקט כולו, כולל כל סביבות העבודה והשפות. כדי להציג תגובות רק על חלק מהמאמרים, החליפו את הפונקציה `shouldShowComments` בקוד מ[שלב 2](#document360-add-javascript). הפונקציה מקבלת את הנתיב של המאמר ומחזירה `true` להצגת תגובות או `false` להסתרתן.

ה-slug של מאמר הוא המקטע האחרון בכתובת ה-URL שלו. לדוגמה, ה-slug של `docs.example.com/docs/set-up-billing` הוא `set-up-billing`.

#### החרגת מאמרים

[inline-code-attrs-start title = 'הסתרת תגובות במאמרים נבחרים'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    var excludedSlugs = ['terms-of-service', 'release-notes'];
    return excludedSlugs.indexOf(path.split('/').pop()) === -1;
}
[inline-code-end]

#### הצגה רק במאמרים נבחרים

[inline-code-attrs-start title = 'הצגת תגובות רק במאמרים נבחרים'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    var includedSlugs = ['set-up-billing', 'troubleshooting'];
    return includedSlugs.indexOf(path.split('/').pop()) !== -1;
}
[inline-code-end]

#### הגבלת תגובות לסביבת עבודה אחת

בפרויקט עם יותר מסביבת עבודה אחת, כתובת ה-URL של המאמר יכולה להכיל את ה-slug של סביבת העבודה, כמו ב-`docs.example.com/v1/docs/set-up-billing`. החליפו את `/v1/` במקטע הנתיב של סביבת העבודה שלכם:

[inline-code-attrs-start title = 'הצגת תגובות בסביבת עבודה אחת'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    return path.indexOf('/v1/') !== -1;
}
[inline-code-end]

ההגדרה `Code inclusion/exclusion conditions` ב-`Connections` > `Integrations` חלה על אינטגרציות. היא אינה חלה על קוד בלשונית `JavaScript`.
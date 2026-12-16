ניתן להדביק את אותו קוד ללא שינוי בכל עמוד שדורש תגובות. לכל עמוד יהיה שרשור תגובות משלו, המזוהה לפי הכתובת של העמוד.

Neocities מספק קובץ HTML ללא סיומת ה-`.html` שלו ומפנה מחדש מ-`/about.html` ל-`/about`. לכן לעמוד יש כתובת אחת ושרשור אחד.

ל-Neocities אין תבניות עמודים, ולכן הקוד מתווסף לכל קובץ HTML בנפרד. אתר שנבנה באמצעות מחולל אתרים סטטי ומועלה ל-Neocities יכול למקם את הקוד פעם אחת בקובץ הפריסה (layout) של המחולל.

## שמירה על שרשור כאשר קובץ משנה את שמו

שינוי שם או העברה של קובץ משנים את הכתובת של העמוד. העמוד יציג אז שרשור חדש וריק, והתגובות הקיימות יישארו מחוברות לכתובת הישנה.

כדי לשמור על התגובות מחוברות לעמוד ללא תלות בשם הקובץ שלו, יש להגדיר `urlId` קבוע:

[inline-code-attrs-start title = 'קוד FastComments ל-Neocities עם urlId קבוע'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: 'about'
    });
</script>
[inline-code-end]

יש להשתמש ב-`urlId` שונה בכל עמוד. עמודים שמשתמשים באותו `urlId` יציגו את אותו שרשור. ראו [כיצד תגובות קשורות לעמודים ולמאמרים](/guide-customizations-and-configuration.html#url-id) לפרטים.
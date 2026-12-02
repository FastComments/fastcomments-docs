ב-HTML של התבנית, מצאו את תג הסגירה `{/block:Posts}`. Tumblr מציג את כל מה שנמצא בין `{block:Posts}` ל-`{/block:Posts}` פעם אחת עבור כל פוסט. הדביקו את הקוד הבא ישירות לפני `{/block:Posts}`:

[inline-code-attrs-start title = 'קוד FastComments עבור Tumblr'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{block:PermalinkPage}
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{PostID}',
        url: {JSPermalink}
    });
</script>
{/block:PermalinkPage}
[inline-code-end]

כאשר אתם מחוברים ל-FastComments, קטע הקוד מכיל את מזהה הדייר (tenant ID) שלכם במקום `demo`. אם הוא עדיין מציג `tenantId: 'demo'`, התחברו וטענו מחדש את הדף הזה, או החליפו את `demo` במזהה הדייר שלכם.

כדי לבדוק את התוצאה, לחצו על `Update Preview`. כשתסיימו, לחצו על חץ החזרה, ואז לחצו על `Save`.

הקוד פועל כך:

- `{block:PermalinkPage}` מציג את תוכנו רק בדפי ה-permalink של פוסטים, כך שהווידג'ט לא מתווסף לדפים המציגים מספר פוסטים.
- `{PostID}` הוא המזהה המספרי של הפוסט ומשמש כ-`urlId`. שרשור התגובות נשאר מקושר לפוסט גם אם ה-permalink שלו משתנה.
- `{JSPermalink}` מפיק את ה-permalink של הפוסט כמחרוזת JavaScript, כולל המרכאות. הוא נשמר כקישור לפוסט בהתראות ובכלי הניהול.

כדי למקם את הווידג'ט במקום אחר בדף ה-permalink, העבירו את הקוד למיקום אחר בתוך בלוק `{block:Posts}`.
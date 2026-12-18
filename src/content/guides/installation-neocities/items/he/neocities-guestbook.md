ספר אורחים הוא עמוד עם שרשור תגובות יחיד שמבקרים חותמים בו. ב-Neocities זהו קובץ HTML נפרד שמכיל את הווידג'ט של FastComments.

1. ב-[Dashboard](https://neocities.org/dashboard) של Neocities, לחצו על `New File`.
2. הזינו `guestbook.html` ולחצו על `Create`.
3. עברו עם העכבר מעל `guestbook.html` ולחצו על `Edit`.
4. החליפו את תוכן הקובץ בעמוד הבא.
5. לחצו על `Save`.

[inline-code-attrs-start title = 'עמוד ספר אורחים ב-Neocities'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Guestbook</title>
</head>
<body>
    <h1>Guestbook</h1>
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            defaultSortDirection: 'NF',
            showLiveRightAway: true
        });
    </script>
</body>
</html>
[inline-code-end]

העמוד מתפרסם בכתובת `/guestbook` באתר. קישרו אליו מהעמודים האחרים, למשל באמצעות `<a href="/guestbook">Guestbook</a>`.

הקוד מגדיר שתי אפשרויות:

- `defaultSortDirection: 'NF'` מציג את הרשומות החדשות ביותר ראשונות.
- `showLiveRightAway: true` מוסיף רשומות חדשות לעמוד בזמן שמבקרים חותמים. בלי זה, רשומות חדשות מוסתרות מאחורי כפתור כמו "Show 2 New Comments". ראו [Show Live Comments Right Away](/guide-customizations-and-configuration.html#show-live-right-away).

כדי להוסיף את ספר האורחים לעמוד קיים, הדביקו רק את ה-`<div>` ואת שני תגי ה-`<script>` לעמוד הזה.

רשומות מנוהלות מעמוד [Moderate Comments](https://fastcomments.com/auth/my-account/moderate-comments) בלוח הבקרה של FastComments. כדי להחזיק רשומות חדשות עד לאישורן, ראו [How Approvals Work](/guide-moderation.html#moderation-approvals).

העמוד [Modern Guestbook](https://fastcomments.com/modern-guestbook) מתאר מה ספר אורחים של FastComments מספק ומציג את אותו קוד עבור פלטפורמות אתרים אחרות.
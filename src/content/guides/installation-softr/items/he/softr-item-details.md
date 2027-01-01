השלבים הללו חלים על אפליקציות Softr Classic.

בלוק Item Details מציג כל רשומה באותו דף. הרשומה נבחרת על ידי ה-URL, למשל `https://yourapp.softr.app/item-details?recordId=XXXXX`. בלוק Custom Code אחד בדף זה משרת את כל הרשומות, והקוד משתמש במזהה הרשומה כדי לזהות את שרשור התגובות.

1. פתחו את הדף המכיל את בלוק Item Details ב-Softr Studio.
2. הוסיפו בלוק מתחת לבלוק Item Details, ובחרו `Static`, ואז `Custom code`.
3. פתחו את הגדרות הבלוק והדביקו את הקוד הבא:

[inline-code-attrs-start title = 'קוד FastComments ל-Item Details ב-Softr'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function () {
        var recordId = new URLSearchParams(window.location.search).get('recordId');

        if (!recordId) {
            // כתובות SEO של Softr מסתיימות ב-/r/ ואחריו מזהה הרשומה.
            var match = window.location.pathname.match(/\/r\/([^\/]+)\/?$/);
            recordId = match ? match[1] : null;
        }

        // ללא רשומה אין שרשור להציג.
        if (!recordId) {
            return;
        }

        window.fcConfigs = [{
            tenantId: 'demo',
            urlId: 'softr-record-' + recordId,
            url: window.location.href,
            pageTitle: document.title
        }];
    })();
</script>
[inline-code-end]

החליפו את `demo` במזהה ה-tenant שלכם, המוצג ב[דף קוד החשבון](https://fastcomments.com/auth/my-account/get-acct-code).

פרסמו את האפליקציה, ואז פתחו שתי רשומות מהרשימה שלכם. לכל רשומה יש שרשור תגובות משלה.

#### כתובות URL של רשומות

Softr מתעד שתי צורות URL עבור רשומה: פרמטר השאילתה `recordId`, והצורה ה-SEO `https://yourdomain.com/page-name/SEO-slug/r/recordID`. הקוד קורא את מזהה הרשומה מכל אחת מהצורות.

אם ה-URL אינו מכיל מזהה רשומה, הקוד אינו מציג את הווידג'ט.

#### שימוש במספר דפי Item Details

השרשור מזוהה לפי מזהה הרשומה ולא לפי הדף. אם שני דפי Item Details מציגים את אותה רשומה, שניהם יציגו את אותן תגובות. כדי להפריד בין השרשורים, שנו את הקידומת `softr-record-` באחד מהדפים. ראו [URL ID](/guide-customizations-and-configuration.html#url-id) לפרטים.
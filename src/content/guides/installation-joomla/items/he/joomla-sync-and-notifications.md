הכרטיסייה **Sync and Notifications** של התוסף מעדכנת את FastComments במאמרים שלכם ומודיעה לכותבים באימייל על תגובות חדשות. שתי הפונקציות דורשות את ה-API Secret.

<div class="screenshot white-bg">
    <div class="title">הגדרות סנכרון והתראות</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-sync-settings.webp" alt="הגדרות סנכרון והתראות" />
</div>

## סנכרון עמודים

כאשר **Sync Pages** מופעל (ברירת המחדל), שמירת מאמר מעדכנת את הכותרת וה-URL שלו ב-FastComments, כך שלוח הפיקוח ומודולי Recent Discussions ו-Top Pages מציגים את הכותרת הנוכחית. מחיקת מאמר, על ידי ריקונו מסל המחזור, מוחקת את התגובות שלו ב-FastComments. שרשור שמאמר אחר עדיין משתמש בו באמצעות Thread Identifier אינו נמחק.

## אימיילים לכותבים

כאשר **Email Authors** מופעל, התוסף שולח אימייל לכותב המאמר כאשר תגובה חדשה על המאמר מאושרת. הוא משתמש בהגדרות הדואר של Joomla. התוסף מקבל תגובות באמצעות webhook של FastComments:

1. בחשבון ה-FastComments שלכם, עברו אל [Settings > Webhooks](https://fastcomments.com/auth/my-account/manage-data/webhooks).
2. הוסיפו webhook עבור תגובות חדשות ומעודכנות עם ה-URL הבא, תוך החלפת `example.com` בכתובת האתר שלכם:

```
https://example.com/index.php?option=com_ajax&group=content&plugin=fastcomments&format=raw
```

התוסף מאמת את חתימת ה-HMAC של כל בקשה באמצעות ה-API Secret שלכם ודוחה בקשות ללא חתימה עם HTTP 403.

כל תגובה שולחת לכל היותר אימייל אחד. תגובה המוחזקת לאישור שולחת את האימייל שלה כאשר היא מאושרת, אם הדבר מתרחש בתוך יום מהפרסום. ספאם ותגובות של כותב המאמר אינם שולחים אימייל.
הגדרות התוסף נמצאות ב-`System > Manage > Plugins > Content - FastComments`. המודולים משתמשים ב-Tenant ID, באזור (region) ובהגדרות ה-SSO של התוסף, ולכן זה המקום היחיד שבו יש להזין אותם.

<div class="screenshot white-bg">
    <div class="title">הגדרות התוסף</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-plugin-settings.webp" alt="הגדרות התוסף" />
</div>

## כרטיסיית Plugin

| הגדרה | תיאור |
|---|---|
| **Tenant ID** | ה-Tenant ID שלך ב-FastComments, מתוך [Settings > API/SSO](https://fastcomments.com/auth/my-account/api). נדרש. |
| **API Secret** | מאותו עמוד. נדרש עבור Secure SSO, סנכרון עמודים ואימיילים של מחברים. |
| **Data Region** | **United States** עבור חשבונות ב-fastcomments.com, **European Union** עבור חשבונות ב-eu.fastcomments.com. **Custom** מציג שדות CDN URL ו-Site URL עבור פריסה ייעודית. |
| **Commenting Style** | Comments, Live Chat, Collab Chat, Collab Chat + Comments, או Image Chat. ראה Commenting Styles. |
| **Comment Counts in Listings** | מציג את מספר התגובות של כל מאמר בתצוגות קטגוריה, בלוג, מומלצים וארכיון. |

## כרטיסיית Where to Show

| הגדרה | תיאור |
|---|---|
| **Who Sees Comments** | רמת הרשאת הצפייה שנדרשת ממבקר כדי לראות תגובות ומספרי תגובות. ברירת המחדל היא Public. |
| **Categories** | כל הקטגוריות, רק הקטגוריות הנבחרות, או כל הקטגוריות פרט לנבחרות. תתי-קטגוריות אינן נכללות באופן אוטומטי. |

השתמשו ב-**Who Sees Comments** כדי להגביל תגובות לקבוצת משתמשים. הגדרת ה-**Access** של התוסף עצמו, בעמודה הימנית, חייבת להישאר Public, מכיוון ש-webhooks של FastComments מגיעים לאתר כאורחים.

כל מאמר יכול לעקוף כללים אלה מהכרטיסייה שלו של FastComments בעורך המאמרים. ראה Per-Article Settings.

## מזהי שרשורים

שרשור התגובות של כל מאמר מזוהה באמצעות `joomla-article-<id>`, תוך שימוש במזהה המספרי של המאמר, כך שהשרשור נשאר זהה כאשר הכותרת, הכינוי (alias) או הקטגוריה של המאמר משתנים. כתובת ה-URL של העמוד שנשלחת עם השרשור היא ה-URL הקנוני של המאמר, ללא פרמטרים למעקב כגון `utm_source`.

<sup>שימו לב!</sup> ווידג'ט התגובות מוצג רק בתצוגת מאמר בודד. תצוגות קטגוריה, בלוג, מומלצים וארכיון מציגות מספר תגובות כאשר **Comment Counts in Listings** מופעל.
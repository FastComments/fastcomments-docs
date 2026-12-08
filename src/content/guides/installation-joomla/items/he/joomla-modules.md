חבילה זו מתקינה ארבעה סוגי מודולים. ג'ומלה לא מציבה אותם באף עמוד עד שתעשה זאת בעצמך.

| מודול | תיאור |
|---|---|
| **FastComments - Widget** | תגובות, צ'אט חי, צ'אט שיתופי או צ'אט תמונות בכל עמוד. |
| **FastComments - Recent Comments** | התגובות האחרונות בכל האתר שלך. |
| **FastComments - Recent Discussions** | העמודים עם פעילות הדיון האחרונה. |
| **FastComments - Top Pages** | העמודים עם הכי הרבה תגובות שלך. |

## הוספת מודול

1. עבור אל `Content > Site Modules` ולחץ על `New`.
2. בחר אחד מהמודולים מסוג `FastComments - ...`.
3. בחר מיקום תבנית, למשל סרגל צד.
4. השתמש ב-**Menu Assignment** וב-**Access** כדי לבחור באילו עמודים הוא יוצג ומי יראה אותו.
5. שמור.

המודולים משתמשים ב-Tenant ID, באזור ובהגדרות ה-SSO של התוסף. Recent Comments, Recent Discussions ו-Top Pages יכולים להגדיר Tenant ID משלהם, ו-Recent Comments ו-Recent Discussions קובעים את מספר הפריטים להצגה (1 עד 50). הלשונית Advanced מכילה את אפשרויות Layout, Module Class ו-Caching של מודולי הליבה.

<div class="screenshot white-bg">
    <div class="title">תגובות אחרונות בסרגל צד</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-recent-comments.webp" alt="תגובות אחרונות בסרגל צד" />
</div>

## מודול Widget

<div class="screenshot white-bg">
    <div class="title">מודול Widget מוגדר כצ'אט חי בכל האתר</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-widget-module.webp" alt="מודול Widget מוגדר כצ'אט חי בכל האתר" />
</div>

| הגדרה | תיאור |
|---|---|
| **Widget** | תגובות, צ'אט חי, צ'אט שיתופי, צ'אט שיתופי + תגובות, או צ'אט תמונות. |
| **Thread Identifier** | כשהשדה ריק, לכל עמוד יש שרשור משלו: עמוד מאמר משתמש בשרשור של המאמר, ועמודים אחרים משתמשים בכתובת ה-URL שלהם. ערך כלשהו גורם לכל העמודים שבהם המודול מוצג לשתף את אותו שרשור, למשל `site-chat` עבור צ'אט חי בכל האתר. |
| **Content Selector** | עבור צ'אט שיתופי וצ'אט תמונות, סלקטור CSS לאלמנט שאליו יש לחבר את הווידג'ט. |

מודול ה-Widget מציב את FastComments בעמודים שהתוסף אינו מכסה, כמו עמודי יצירת קשר, עמודי קטגוריה ורכיבים של צד שלישי. בעמוד מאמר הוא יכול להוסיף ווידג'ט שונה לשרשור של המאמר, למשל צ'אט חי לצד התגובות של התוסף. הוא אינו מציג שוב ווידג'ט שהעמוד כבר מציג עבור אותו שרשור, ולכן מודול תגובות בעמוד מאמר שבו התוסף מציג תגובות לא יציג דבר.
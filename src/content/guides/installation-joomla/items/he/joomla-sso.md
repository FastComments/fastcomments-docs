עם SSO, או כניסה יחידה (Single Sign-On), משתמשים שמחוברים לאתר ה-Joomla שלכם מגיבים תחת חשבון ה-Joomla שלהם. אין צורך ליצור חשבונות נפרדים ואין סנכרון משתמשים להרצה. ההגדרות נמצאות בלשונית **Single Sign-On** של התוסף.

<div class="screenshot white-bg">
    <div class="title">הגדרות Single Sign-On</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-sso-settings.webp" alt="הגדרות Single Sign-On" />
</div>

## מצבי SSO

### None

ברירת המחדל. מבקרים מגיבים כאורחים או עם חשבון FastComments.

### Secure

חותם את זהות כל משתמש באמצעות ה-API Secret שלכם בשיטת [HMAC-SHA256](https://en.wikipedia.org/wiki/HMAC), כך ש-FastComments יכולה לאמת אותה. זהו המצב היחיד שמונע ממבקר לפרסם תחת משתמש אחר, והוא המצב המומלץ לאחר הגדרת ה-API Secret. עד שיוזן API Secret, המצב Secure פועל כמו None, כך שהווידג'ט לעולם לא יבקש ממשתמשים מחוברים להתחבר שוב.

### Simple

מעביר את שם המשתמש, האימייל והאווטאר ל-FastComments ללא חתימה. אין צורך ב-API Secret.

## הגדרות נוספות

| הגדרה | תיאור |
|---|---|
| **Commenter Name** | הצגת ה-**Name** או ה-**Username** של Joomla בתגובות. |
| **Gravatar Avatars** | שימוש ב-Gravatar של כל משתמש כאווטאר שלו. כתובת ה-Gravatar מכילה גיבוב (hash) של כתובת האימייל של המשתמש. |

משתמשי Super Users של Joomla מועברים ל-FastComments כמנהלים, כך שהם יכולים לנהל תגובות מתוך הווידג'ט. קישורי ההתחברות וההתנתקות של הווידג'ט מפנים לדף ההתחברות של Joomla ולמשימת ההתנתקות, ומחזירים את המשתמש למאמר.

<sup>(אופציונלי)</sup> הוסיפו את המנהלים שלכם ל-[Users & Administrators](https://fastcomments.com/auth/my-account/users) ואת המפקחים ל-[Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators) כדי לאפשר מעקב סטטיסטיקות עבורם.

## שינוי נתוני המשתמש

לפני שנתוני המשתמש נחתמים, התוסף מפעיל את האירוע `onFastCommentsUserData`. תוסף יכול לשנות את הנתונים, למשל כדי להוסיף `displayLabel` או להגדיר `isModerator` עבור קבוצת משתמשים. ארגומנטי האירוע הם `subject` (משתמש ה-Joomla), `userData` ו-`mode` (`secure` או `simple`). ב-[README](https://github.com/FastComments/fastcomments-joomla#changing-the-sso-user-data) יש דוגמה לתוסף.

להסבר כללי על אופן הפעולה של SSO, ראו את [מדור SSO](/guide-customizations-and-configuration.html#sso) בתיעוד ההתאמה האישית.
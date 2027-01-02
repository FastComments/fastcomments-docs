הווידג'ט של התגובות טוען הרחבה רק כאשר הסקריפט שלה מגיע ממקור שהחשבון שלך מאפשר. אחרת ההרחבה מדולגת ו
שאר הווידג'ט נטען כרגיל.

הרחבה נטענת כאשר ה-`path` שלה הוא אחד מהבאים:

- בדומיין שהוגדר עבור החשבון שלך, בעמוד <a href="https://fastcomments.com/auth/my-account/configure-domains" target="_blank">My Domains</a>.
- סקריפט שהוספת לסקריפטים המותרים שלך.
- בדומיין שהוספת לדומיינים המותרים שלך, או בתת-דומיין שלו.
- ב-`localhost`, לצורכי פיתוח.

#### אישור סקריפטים ודומיינים

אם אתה מאחסן את ההרחבות שלך במקום אחר מלבד האתר שלך, למשל ב-CDN, הוסף את המקום הזה בעמוד
<a href="https://fastcomments.com/auth/my-account/extension-sources" target="_blank">Extension Sources</a>. העמוד הזה לא מופיע ב
תפריט הדשבורד. ניתן למצוא אותו גם על ידי הקלדת `extension` בתיבת החיפוש בראש הדשבורד. עליך להיות מנהל חשבון
כדי לפתוח אותו.

[app-screenshot-start url='/auth/my-account/extension-sources'; selector = '.content'; alt='עמוד Extension Sources עם רשימת סקריפטים מותרים ורשימת דומיינים מותרים, לכל אחד שדה להוספת נוסף'; title='Extension Sources' app-screenshot-end]

ישנן שתי רשימות:

- **Allowed Scripts** מאפשר סקריפט אחד לפי כתובת ה-`https` המלאה שלו, למשל `https://cdn.jsdelivr.net/gh/my-company/my-extension@1.0.0/my-extension.min.js`.
  מחרוזת השאילתה מתעלמת, כך שתוכל עדיין להוסיף משהו כמו `?v=2` ל-`path` כדי לעקוף מטמונים.
- **Allowed Domains** מאפשר כל סקריפט בדומיין ובתתי-הדומיינים שלו, למשל `static.example.com`.

לכל רשימה יכולות להיות עד 100 כניסות. הן אינן מחויבות כדומיינים, ולא ניתן להשתמש בווידג'ט התגובות עליהן אלא אם הן מוגדרות גם
תחת My Domains.

שינויים עשויים להיכנס לתוקף עד לדקה.

#### CDNs ציבוריים

הרחבות יכולות לקרוא ולשנות הכל בווידג'ט התגובות, ולכן אפשר רק מקומות שאתה סומך עליהם.

CDNs ציבוריים ומאחסני קבצים כמו `cdn.jsdelivr.net`, `unpkg.com` ו-`raw.githubusercontent.com` לא ניתנים להוספה כדומיין, מכיוון שכל אחד
יכול לפרסם שם סקריפט. במקום זאת, הוסף את הכתובת של הסקריפט שלך ל-Allowed Scripts, וכלול בה גרסה אם ה-CDN תומך בכך.

#### שימוש ב-API

שתי הרשימות הן חלק מאובייקט ה-`Tenant`, בתור `allowedExtensionScripts` ו-`allowedExtensionDomains`. ניתן להגדיר אותן
בעת <a href="/guide-api.html#tenant-post">יצירה</a> או <a href="/guide-api.html#tenant-patch">עדכון</a> של tenant.

#### ההרחבה שלי לא נטענת

בדוק ש:

- ה-`path` מתחיל ב-`https://`.
- הדומיין ב-`path` מוגדר עבור החשבון שלך, או שהסקריפט או הדומיין שלו רשומים בעמוד Extension Sources.
- ה-`tenantId` בהגדרות הווידג'ט הוא החשבון שאליו הוספת אותו.
- הכתובת ב-Allowed Scripts כוללת את אותו נתיב כמו זה שבו אתה משתמש, כולל אותיות גדולות וקטנות.
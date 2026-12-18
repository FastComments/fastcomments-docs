#### אופן הצגת התגובות בקורסים שלך

לאחר שהאינטגרציה של LTI מופעלת וה-External App מותקן, FastComments עובד באופן אוטומטי בהתאם למיקומים (placements) שהגדרת:

#### תצוגת מטלה (Assignment View)

אם מיקום **Assignment View** מופעל, תגובות מופיעות באופן אוטומטי מתחת לכל מטלה בקורס. סטודנטים ומרצים רואים אזור תגובות משורשר כשהם צופים במטלה. אין צורך בהגדרה נוספת עבור כל מטלה.

לכל מטלה יש שרשור תגובות נפרד משלה.

#### כפתור ב-Rich Content Editor

אם מיקום **Editor Button** מופעל, מרצים יכולים להוסיף את FastComments לכל תוכן שמשתמש ב-Rich Content Editor:

1. ערכו **Page**, **Quiz** או **Announcement**.
2. בסרגל הכלים של ה-Rich Content Editor, לחצו על הכפתור **FastComments**.
3. בחרו סגנון תגובות: **Comments**, **Collab Chat** או **Collab Chat + Comments**. עבור סגנונות ה-Collab Chat, תנו לקריאה כותרת והדביקו את הטקסט שלה. ראו [סגנונות תגובה](#canvas-lms-commenting-styles).
4. לחצו על **Add**. FastComments מוטמע בתוך התוכן.
5. שמרו את הדף.

כשסטודנטים צופים בדף, ה-FastComments המוטמע נטען עם שרשור ייחודי לאותו דף.

#### מודולים (Modules)

מרצים יכולים גם להוסיף את FastComments כפריט מודול, שהיא הדרך הרגילה להקצות קריאה בסגנון Collab Chat:

1. פתחו את דף ה-**Modules** של הקורס.
2. לחצו על **+** במודול כדי להוסיף פריט, ובחרו **External Tool**.
3. לחצו על **FastComments** ברשימה.
4. בחרו סגנון תגובות, ועבור Collab Chat תנו לקריאה כותרת והדביקו את הטקסט שלה. לחצו על **Add**.
5. לחצו על **Add Item**. פרסמו את הפריט כשאתם מוכנים שסטודנטים יראו אותו.

Canvas מציג את כותרת הדף של פריט המודול מתוך כותרת הקריאה. סטודנטים פותחים את הפריט ורואים את הקריאה, עם Collab Chat מחובר אליה.

**FastComments לא מופיע תחת External Tool?** מיקום פריט המודול נוסף בדצמבר 2026. Canvas קורא את המיקומים של כלי כשה-Developer Key נשמר, ולכן מפתחות שנוצרו לפני כן מציעים רק את מיקומי Assignment View ו-Editor Button. מנהל Canvas יכול להוסיף אותו על ידי פתיחת **Admin > Developer Keys**, עריכת המפתח של FastComments ושמירתו שוב, כך ש-Canvas יטען מחדש את התצורה מה-Configuration URL שלכם. אם FastComments הותקן באמצעות Dynamic Registration לפני כן, <a href="https://fastcomments.com/auth/my-account/help" target="_blank">צרו קשר איתנו</a> ונעזור לכם להוסיף את המיקום. בינתיים, ה-Editor Button כבר מציע את כל סגנונות התגובה.

#### SSO אוטומטי

בכל מיקום, סטודנטים מחוברים באופן אוטומטי באמצעות חשבון ה-Canvas שלהם. שמות, כתובות אימייל ותמונות פרופיל מסונכרנים דרך ה-LTI launch, ואין צורך בהתחברות נפרדת.

#### נעילת גישה ציבורית (מומלץ)

כברירת מחדל, נתוני התגובות של FastComments קריאים לציבור. כל מי שיכול לנחש את ה-URL של שרשור או נקודת קצה של API יכול לצפות בתגובות שלו, גם מחוץ ל-Canvas. עבור דיוני קורס, כמעט בוודאות תרצו להגביל את הצפייה לסטודנטים רשומים בלבד.

פתחו את <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">דף ההתאמה האישית של הווידג'ט</a> וצרו כלל עם **Require SSO To View Comments** מופעל, ולאחר מכן הגדירו את רמת האבטחה ל-**Secure SSO** כך ששרשורים ייטענו רק דרך ה-LTI launch החתום.

ראו [הגנה על שרשורי תגובות באמצעות Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments) להדרכה המלאה, כולל כיצד להגביל את הכלל לדומיין או לדף בודד.
FastComments תומך גם ב-LTI 1.3 Dynamic Registration ב-Canvas. במקום ליצור Developer Key ולהעתיק Client ID באופן ידני, Canvas רושם את FastComments עבורך, וקוד הרשמה מקשר אותו לחשבון ה-FastComments שלך.

#### קבלת קוד הרשמה

1. עבור אל <a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">עמוד הגדרות ה-LTI 1.3 של FastComments שלך</a>.
2. השאר את **Platform** על **Auto-detect** ולחץ על **Generate URL**.
3. שמור את ה-URL שמופיע. הקוד הוא החלק האחרון שלו. הוא פג תוקף 30 דקות לאחר היווצרותו ועובד פעם אחת בלבד.

#### רישום FastComments ב-Canvas

1. התחבר ל-Canvas כמנהל מערכת ועבור אל **Admin** > החשבון שלך > **Apps** > **Manage**.
2. לחץ על **Install a New App**, בחר **Dynamic Registration**, והזן את **Dynamic Registration URL** הבא:

   ```
   https://fastcomments.com/lti/v1p3/register
   ```

3. Canvas פותח מסך של FastComments המבקש קוד הרשמה. הדבק את ה-URL מהשלב הקודם (או רק את הקוד בסופו) ולחץ על **Connect**.
4. סקור את האפליקציה ב-Canvas והשלם את ההתקנה. FastComments מבקש את מיקומי ה-**Assignment View**, **Rich Content Editor** ו-**Link Selection** (פריט מודול) ואת רמת הפרטיות **Public**, כך ששמות, אימיילים ותמונות פרופיל משמשים להתחברות של תלמידים ומורים.

ההגדרה החדשה מופיעה ב-<a href="https://fastcomments.com/auth/my-account/canvas-lti-config" target="_blank">עמוד ה-Canvas LTI של FastComments שלך</a>, וההשקות פועלות באותו אופן כמו הגדרה שנוצרה עם Developer Key. המשך עם [Add to a Course](#canvas-lms-add-to-course).

אם מסך הקוד אומר שהקוד לא נמצא, פג תוקפו או שהוא כבר נוצל. צור URL חדש ונסה שוב.
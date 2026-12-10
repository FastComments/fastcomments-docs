FastComments תומך גם ב-LTI 1.3 Dynamic Registration ב-Canvas. במקום ליצור Developer Key ולהעתיק Client ID באופן ידני, Canvas רושם את FastComments עבורכם, וקוד רישום מקשר אותו לחשבון ה-FastComments שלכם.

#### קבלת קוד רישום

1. עברו ל<a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">דף תצורת ה-LTI 1.3 של FastComments שלכם</a>.
2. השאירו את **Platform** על **Auto-detect** ולחצו על **Generate URL**.
3. שמרו את ה-URL שמופיע. הקוד הוא החלק האחרון שלו. הוא פג תוקף 30 דקות לאחר היווצרותו ופועל פעם אחת בלבד.

#### רישום FastComments ב-Canvas

1. התחברו ל-Canvas כמנהל מערכת ועברו אל **Admin** > החשבון שלכם > **Apps** > **Manage**.
2. לחצו על **Install a New App**, בחרו **Dynamic Registration**, והזינו את **Dynamic Registration URL** הבא:

   ```
   https://fastcomments.com/lti/v1p3/register
   ```

3. Canvas פותח מסך FastComments המבקש קוד רישום. הדביקו את ה-URL מהשלב הקודם (או רק את הקוד בסופו) ולחצו על **Connect**.
4. סקרו את האפליקציה ב-Canvas והשלימו את ההתקנה. FastComments מבקש את המיקומים **Assignment View** ו-**Rich Content Editor** ואת רמת הפרטיות **Public**, ולכן שמות, כתובות דוא"ל ותמונות פרופיל משמשים להתחברות של תלמידים ומורים.

התצורה החדשה מופיעה ב<a href="https://fastcomments.com/auth/my-account/canvas-lti-config" target="_blank">דף ה-Canvas LTI של FastComments שלכם</a>, וההפעלות עובדות באותו אופן כמו תצורה שנוצרה עם Developer Key. המשיכו אל [Add to a Course](#canvas-lms-add-to-course).

אם מסך הקוד אומר שהקוד לא נמצא, פג תוקפו או שכבר נעשה בו שימוש. צרו URL חדש ונסו שוב.
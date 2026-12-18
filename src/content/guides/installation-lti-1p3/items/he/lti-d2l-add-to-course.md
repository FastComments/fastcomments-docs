עמוד זה מכסה הוספת FastComments לקורס ב-Brightspace לאחר שמנהל מערכת רשם את הכלי ויצר פריסה (deployment). אם הכלי עדיין לא נרשם, ראו תחילה את מדריך הרישום ל-D2L.

<div class="screenshot white-bg">
    <div class="title">FastComments מוטמע כנושא יחידה ב-Brightspace</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-d2l-comments-in-unit.png" alt="FastComments פועל בתוך יחידה ב-Brightspace, עם תגובות משורשרות ובורר @-mentions" />
</div>

Brightspace מציע שתי חוויות כתיבת תוכן: **Classic Content** ואת **New Content Experience** (המכונה גם **Lessons**). שתיהן חושפות את FastComments, אך נתיבי התפריט שונים. כל סעיף להלן מכסה את שתיהן כאשר הן שונות.

#### איתור הכלי FastComments

הכלי FastComments מופיע בשני מקומות בתוך עורך תוכן הקורס:

1. בורר הפעילויות, המושג באמצעות כפתור **Add Existing** של מודול/יחידה (מסומן **Add Existing Activities** בגרסאות Brightspace ישנות יותר). FastComments מופיע ישירות בבורר בגרסאות Brightspace הנוכחיות; בגרסאות ישנות הוא מקונן תחת תפריט משנה **External Learning Tools**. כל אחד מהנתיבים מוסיף את FastComments כנושא עצמאי.
2. תיבת הדו-שיח **Insert Stuff** בתוך עורך ה-HTML, תחת **LTI Advantage**. אפשרות זו מטמיעה את FastComments בתוך נושא HTML באמצעות תהליך ה-LTI deep linking.

אם FastComments לא מופיע באף אחד מהבוררים, הפריסה אינה מופעלת עבור יחידת הארגון (org unit) שמחזיקה את הקורס. בקשו ממנהל ה-Brightspace שלכם לפתוח **Admin Tools** > **Manage Extensibility** > **LTI Advantage** > כלי FastComments > **View Deployments**, לפתוח את הפריסה ולהוסיף את יחידת הארגון של הקורס (או יחידת ארגון הורה) תחת **Org Units**.

#### הוספת FastComments כנושא במודול

Classic Content:

1. פתחו את הקורס ולחצו על **Content** בסרגל הניווט.
2. בחרו את המודול שאמור להכיל את הדיון (או צרו אחד באמצעות **Add a module**).
3. לחצו על **Add Existing** (ב-Brightspace ישן: **Add Existing Activities** > **External Learning Tools**).
4. בבורר, לחצו על **FastComments**. Brightspace יוצר נושא במודול ומחזיר אתכם לתצוגת התוכן.
5. לחצו על הנושא החדש. שנו את שמו למשהו תיאורי כמו `FastComments Discussion` באמצעות עורך הכותרת המוטמע.

New Content Experience (Lessons):

1. פתחו את הקורס ולחצו על **Content**.
2. פתחו את היחידה והשיעור שאמורים להכיל את הדיון.
3. לחצו על **Add** > **Existing Activity** ובחרו **FastComments** (ב-Brightspace ישן: מקונן תחת **External Learning Tools**).
4. הפעילות מתווספת לשיעור.
5. לחצו על כותרת הפעילות כדי לשנות את שמה.

בפעם הראשונה שכל משתמש (מרצה או סטודנט) פותח את הנושא, FastComments מאתחל את השרשור עבור קישור המשאב (resource link) הזה. השרשור קשור למזהה קישור המשאב, ולכן שינוי שם או העברה של הנושא אינם משנים איזה שרשור נטען.

#### הטמעת FastComments בתוך נושא HTML

השתמשו בתהליך זה כאשר אתם רוצים שהתגובות יופיעו מתחת לקריאה, סרטון או תוכן אחר בתוך אותו דף נושא, ולא כנושא נפרד.

1. פתחו או צרו נושא HTML במודול/שיעור.
2. לחצו על **Edit HTML** כדי לפתוח את עורך ה-HTML של Brightspace.
3. מקמו את הסמן במקום שבו שרשור התגובות אמור להופיע.
4. לחצו על כפתור **Insert Stuff** (סמל פאזל בסרגל הכלים של העורך).
5. בתיבת הדו-שיח Insert Stuff, גללו אל **LTI Advantage** ולחצו על **FastComments**.
6. FastComments יבקש סגנון תגובות. השאירו **Comments** עבור שרשור תגובות, או בחרו **Collab Chat** (או **Collab Chat + Comments**) והדביקו טקסט קריאה לסטודנטים לסמן ולדון בו בתוך הדף. לחצו על **Add**. ראו [סגנונות תגובה](#lti-commenting-styles).
7. Brightspace חוזר לעורך ה-HTML עם בלוק placeholder המייצג את הפעלת ה-LTI. לחצו על **Save and Close** בנושא.

כאשר הנושא נטען, Brightspace מחליף את ה-placeholder ב-iframe שמפעיל את FastComments באופן אוטומטי באמצעות LTI. הסטודנטים רואים את שרשור הדיון בתוך הדף.

נושא HTML יחיד יכול להכיל מספר הטמעות FastComments עם deep link. לכל הטמעה יש שרשור משלה, מכיוון שכל deep link מייצר מזהה קישור משאב ייחודי.

#### נושא מודול מול Quicklink מוטמע

בחרו בגישת **נושא המודול** כאשר:

- הדיון הוא הפעילות העיקרית עבור אותו שלב במודול.
- אתם רוצים שהנושא יופיע בתוכן העניינים של Brightspace, במעקב השלמה וב-Class Progress.

בחרו בגישת **ההטמעה המוטמעת** כאשר:

- התגובות צריכות להיות מתחת לתוכן אחר באותו דף.
- אינכם רוצים פריט נפרד הניתן למעקב השלמה בתוכן העניינים.

#### נראות, טיוטה ותנאי שחרור

נושא FastComments חדש גלוי לסטודנטים כברירת מחדל. כדי להסתיר אותו בזמן שאתם מגדירים אותו:

1. בעורך התוכן, לחצו על כותרת הנושא (Classic) או על תפריט שלוש הנקודות של הפעילות (New Content Experience).
2. הגדירו את המצב ל-**Draft** (Classic) או כבו את **Visibility** (New Content Experience).

נושאים בטיוטה בלתי נראים לסטודנטים. מרצים ועוזרי הוראה עדיין רואים אותם עם תג "Draft".

כדי להגביל את הנושא לקבוצה או מקטע ספציפיים:

1. פתחו את הנושא.
2. לחצו על תפריט כותרת הנושא > **Edit Properties In-place** (Classic) או **Edit** > **Restrictions** (New Content Experience).
3. תחת **Release Conditions**, לחצו על **Create**.
4. בחרו **Group enrollment** או **Section enrollment**, בחרו את הקבוצה/מקטע ושמרו.

תנאי שחרור מצטברים עם מיפוי התפקידים המובנה של FastComments. סטודנטים שאינם יכולים לראות את הנושא אינם מקבלים הפעלת LTI.

#### מה סטודנטים רואים בהפעלה הראשונה

כאשר סטודנט לוחץ על הנושא (או טוען נושא HTML עם הטמעה):

1. Brightspace מבצע את הפעלת ה-LTI 1.3 ברקע.
2. FastComments מקבל את שם הסטודנט, האימייל, כתובת ה-avatar ותפקיד ה-LMS, ומחבר אותו אוטומטית. אין בקשת התחברות של FastComments.
3. שרשור התגובות עבור קישור המשאב הזה מוצג בתוך ה-iframe של Brightspace.

מיפוי תפקידים בהפעלה:

- Brightspace `Administrator` הופך ל-**admin** של FastComments עבור השרשור (גישה מלאה לניהול מתחם, מחיקה, חסימה והגדרות).
- Brightspace `Instructor` הופך ל-**moderator** של FastComments (נעיצה, הסתרה, מחיקה, חסימה).
- כל שאר התפקידים (`Learner`, `TeachingAssistant` וכו') הופכים למגיבים רגילים.

תגובות מיוחסות לחשבון ה-Brightspace של הסטודנט. אם הסטודנט עורך את שמו או ה-avatar שלו ב-Brightspace, ההפעלה הבאה של LTI מסנכרנת את השינוי.

#### נעילת גישה ציבורית (מומלץ)

כברירת מחדל, נתוני התגובות של FastComments קריאים לציבור. כל מי שיכול לנחש את ה-URL של שרשור או נקודת קצה של API יכול לצפות בתגובות שלו, גם מחוץ ל-Brightspace. עבור דיוני קורס כמעט בוודאות תרצו להגביל את הצפייה ללומדים רשומים בלבד.

פתחו את <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">דף התאמה אישית של הווידג\'ט</a> שלכם וצרו כלל עם **Require SSO To View Comments** מופעל, ואז הגדירו את רמת האבטחה ל-**Secure SSO** כך שניתן יהיה לטעון שרשורים רק באמצעות הפעלת ה-LTI החתומה.

ראו [הגנה על שרשורי תגובות באמצעות Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments) להדרכה מלאה, כולל כיצד להגביל את הכלל לדומיין או דף בודדים.

#### גובה iframe ושינוי גודל

FastComments פולט את ה-postMessage של `org.imsglobal.lti.frameResize` בכל רינדור של שרשור ובשינויי תוכן (תגובה חדשה, הרחבת תשובות). Brightspace מאזין להודעה זו ומתאים את גובה ה-iframe כך שהשרשור לא ייחתך ולא יציג פס גלילה פנימי.

אם ה-iframe נשאר בגובה קצוב קבוע:

- ודאו שהקורס נטען דרך HTTPS. מאזין ה-postMessage של Brightspace דוחה frames עם תוכן מעורב.
- ודאו שאין הרחבת דפדפן שחוסמת את ערוץ ה-postMessage.
- עבור הטמעות מוטמעות בנושא HTML, ה-HTML הסובב לא חייב לעטוף את ה-iframe בקונטיינר בגובה קבוע. הסירו כל `style="height: ..."` מוטמע מרכיב ההורה.

#### תקלות ייחודיות ל-Brightspace

**הכלי לא מופיע בבורר Add Existing.** הפריסה אינה מופעלת עבור יחידת הארגון של הקורס הזה. מנהל צריך להוסיף את יחידת הארגון (או הורה שלה) לרשימת **Org Units** של הפריסה. רישום הכלי לבדו אינו מספיק; הפריסה קובעת אילו קורסים רואים את הכלי.

**אי-התאמה של `deployment_id` בהפעלה.** FastComments נועל (TOFU-pin) את ה-`deployment_id` הראשון שהוא רואה עבור רישום. אם מנהל מוחק את הפריסה המקורית ויוצר חדשה, הפעלות מהפריסה החדשה נדחות עם שגיאת אי-התאמת פריסה. הפתרון הוא לרשום מחדש את FastComments (ליצור כתובת רישום חדשה (<a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">קבלו אותה כאן</a>) ולהריץ שוב Dynamic Registration); רשומת ההגדרות הישנה מוחלפת.

**הכלי מופעל אך מציג "Invalid LTI launch".** הקורס נמצא במבנה tenant/ארגון שונה מזה שהפריסה מכסה, או שהפריסה הושבתה לאחר הרישום. בדקו שוב את **Admin Tools** > **Manage Extensibility** > **LTI Advantage** > FastComments > מתג **Enabled** ואת רשימת יחידות הארגון של הפריסה.

**שמות ותפקידים חסרים בתוך FastComments.** Brightspace שולח הפעלות LTI עם טענות (claims) של Names and Role Provisioning Services (NRPS). אם קורס שודרג מקישור LTI 1.1 ישן, ההפעלה חסרה טענות `name` ו-`email`. הוסיפו מחדש את נושא FastComments באמצעות **Add Existing** (אל תעבירו את הקישור הישן) כך שההפעלה תשתמש ב-LTI 1.3.

**ההטמעה מציגה מסך התחברות במקום SSO אוטומטי.** נושא ה-HTML הוכנס כ-`<iframe>` רגיל המצביע על FastComments במקום באמצעות **Insert Stuff** > **LTI Advantage**. iframes רגילים מדלגים על הפעלת ה-LTI ומנחיתים משתמשים בדף FastComments הציבורי. מחקו את ה-iframe והכניסו מחדש באמצעות תהליך Insert Stuff.
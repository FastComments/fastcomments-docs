לאחר שמנהל מערכת רשם את FastComments ככלי LTI 1.3 Advantage ואישר את מדיניות המוסד, מרצים מוסיפים אותו לקורסים דרך נקודות ההצבה הסטנדרטיות של Blackboard. השלבים המדויקים שונים בין Ultra Course View ל-Original Course View, ולכן שניהם מתוארים להלן.

#### Ultra Course View

Ultra Course View הוא ברירת המחדל ב-Blackboard Learn SaaS החל מ-2026.

1. פתחו את הקורס ועברו לדף **Course Content**.
2. רחפו או הקישו במקום שבו תרצו ששרשור התגובות יופיע במתאר, ולחצו על כפתור ה-**+** הסגול (הוספת תוכן).
3. בחרו **Content Market**. פאנל ה-Content Market מציג את כל כלי ה-LTI המאושרים והצבות ה-Building Block עבור המוסד שלכם.
4. מצאו את האריח של **FastComments** ולחצו עליו. Blackboard יוצר פריט תוכן במיקום שבו פתחתם את תפריט ה-**+**.
5. הפריט מופיע במתאר כרשומה "Visible to students" כברירת מחדל עבור מרצים שהגדירו **Hide from students** ככבוי בברירת המחדל האישית שלהם. אם ברירת המחדל שלכם היא **Hidden**, הפריט נוצר מוסתר ותוכלו לשנות את בורר הנראות בשורת הפריט כשתהיו מוכנים.
6. כדי לשנות את שם הפריט, לחצו על הכותרת במתאר והקלידו תווית חדשה. הכותרת שהסטודנטים רואים במתאר היא בלתי תלויה במזהה השרשור של FastComments, ולכן שינוי שם בטוח בכל עת.

אם אינכם רואים את **Content Market** כאפשרות, המוסד שלכם הסתיר את ההצבה. ניתן להגיע לאותו בורר גם דרך **More tools** באותו תפריט **+** תחת קבוצת **LTI Tools**.

#### Original Course View

Original Course View עדיין נתמך ב-Learn SaaS ונשאר החוויה העיקרית עבור אתרי Learn 9.1 מתארחים-עצמיים בקו שחרור Q4 2024 CU.

1. פתחו את הקורס והיכנסו ל-**Content Area** (למשל, אזור **Information** או **Content** המוגדר כברירת מחדל בתפריט הקורס).
2. הפעילו את **Edit Mode** באמצעות המתג בפינה השמאלית העליונה של הדף.
3. לחצו על **Build Content** בסרגל הפעולות.
4. תחת תפריט המשנה **Learning Tools**, לחצו על **FastComments**. תפריט המשנה Learning Tools מאוכלס מהצבות כלי LTI 1.3 לאחר שמנהל רושם את הכלי. אם אינכם רואים אותו, עיינו בסעיף ההערות למטה.
5. בטופס **Create FastComments**, הגדירו:
   - **Name**: התווית שהסטודנטים רואים באזור התוכן.
   - **Description**: טקסט אופציונלי המוצג מעל השרשור המוטמע.
   - **Permit Users to View this Content**: מתג זמינות כן/לא.
   - **Track Number of Views**: הפעילו אם תרצו את סטטיסטיקות הצפיות הפר-פריט של Blackboard. FastComments מפעיל ניתוח נתונים משלו באופן עצמאי.
   - **Date and Time Restrictions**: חלונות **Display After** / **Display Until** אופציונליים.
6. שלחו. הכלי מופיע כפריט לחיץ באזור התוכן.

#### הטמעה בתוך פריט או מסמך

בשני מצבי הקורס, מרצים מטמיעים את FastComments בתוך גוף של פריט (Item), מסמך (Document) או כל שדה טקסט עשיר דרך כפתור LTI Advantage של עורך התוכן.

Ultra Course View:

1. צרו או ערכו **Document**.
2. לחצו על **Add content** בתוך גוף המסמך במקום שבו תרצו שהשרשור יופיע.
3. בסרגל הכלים של העורך, פתחו את תפריט **Insert content** ולחצו על **Content Market** (נקודת הכניסה של LTI Advantage / Deep Linking).
4. בחרו **FastComments**. FastComments יבקש סגנון תגובות: השאירו **Comments**, או בחרו **Collab Chat** (או **Collab Chat + Comments**) והדביקו קריאה. לחצו **Add**, ו-Blackboard יכניס בלוק מוטמע בגוף המסמך במיקום הסמן. ראו [סגנונות תגובות](#lti-commenting-styles).
5. שמרו את המסמך. הסטודנטים רואים את השרשור מוצג באופן מוטמע כשהם גוללים על פניו.

Original Course View:

1. ערכו כל פריט עם גוף טקסט עשיר.
2. בסרגל הכלים של עורך התוכן, לחצו על סמל הפלוס **Add Content** ובחרו **Content Market** (מסומן **Add Content from External Tool** בגרסאות Q4 2024 CU ישנות יותר).
3. בחרו **FastComments**, בחרו סגנון תגובות, ולחצו **Add**. העורך מכניס בלוק placeholder המפנה למשאב ה-deep-linked.
4. שלחו את הפריט.

כל הטמעת deep-link מייצרת שרשור FastComments משלה, כך שפריט עם שני בלוקים מוטמעים של FastComments מכיל שני זרמי תגובות עצמאיים.

#### נראות, תנאי שחרור והגבלות קבוצה

פריטי תוכן של FastComments מתנהגים כמו כל פריט תוכן אחר של Blackboard מבחינת כללי בקרת הגישה המופעלים עליהם.

- Ultra: לחצו על בורר הנראות בשורה (**Visible to students**, **Hidden from students**, **Conditional availability**). Conditional availability תומך בחלונות תאריך/שעה, כללי ביצועים מול פריטי פנקס הציונים, וכללי חברים מול קבוצות קורס.
- Original: פתחו את תפריט ההקשר של הפריט ובחרו **Adaptive Release** או **Adaptive Release: Advanced** כדי להגביל את הכלי לפי תאריך, חברות, ציון או סטטוס סקירה. השתמשו ב-**Set Group Availability** בפריט כדי להגביל לקבוצות קורס ספציפיות.

FastComments מכבד את החלטת השער של Blackboard. אם Blackboard מסתיר את הפריט מסטודנט, הפעלת ה-LTI לא מתרחשת עבור אותו סטודנט והוא לא מופיע בתצוגת המנחה.

#### התנהגות פנקס הציונים

FastComments אינו מדווח ציונים חזרה דרך LTI Advantage Assignment and Grade Services. לא נוצרת עמודת ציונים אוטומטית עבור פריטי תוכן של FastComments.

אם ה-tenant של Blackboard שלכם מוגדר ליצור עמודת פנקס ציונים אוטומטית עבור כל פריט תוכן חדש ללא קשר למטא-נתוני ההערכה, עמודה ריקה תופיע בכל מקרה. כדי להסתיר אותה:

- Ultra: פתחו את **Gradebook**, לחצו על כותרת העמודה, בחרו **Edit**, וכבו את **Show to students** וגם **Include in calculations**. או השתמשו ב-**Delete** אם המוסד שלכם מאפשר מחיקת עמודות עבור פריטים ללא הערכה.
- Original: פתחו את **Grade Center**, לחצו על החץ של העמודה, בחרו **Hide from Users (on/off)**, ובאופן אופציונלי **Hide from Instructor View** תחת **Column Organization**.

#### מה סטודנטים רואים

כאשר סטודנט פותח את פריט FastComments או גולל לבלוק מוטמע:

1. Blackboard מפעיל את הודעת ה-LTI 1.3 אל FastComments. הסטודנט מחובר באמצעות SSO עם זהות ה-Blackboard שלו (שם, אימייל, אווטאר, תפקיד) מבלי לראות טופס התחברות.
2. שרשור התגובות מוצג ב-iframe. שרשור, תשובות, אזכורים ותגובות רגש (reactions) כולם זמינים בהתאם להגדרות ווידג'ט התגובות שהוגדרו ב-FastComments.
3. התגובות שלו מיוחסות לחשבון ה-Blackboard שלו. אם הסטודנט עורך את שמו או תמונתו ב-Blackboard מאוחר יותר, ההפעלה הבאה מעדכנת את הפרופיל ב-FastComments.

מיפוי תפקידים מ-Blackboard ל-FastComments:

- **System Administrator** ו-**Course Builder** ממופים ל-**admin** של FastComments.
- **Instructor** ו-**Teaching Assistant** ממופים ל-**moderator** של FastComments.
- **Student**, **Guest** ו-**Observer** ממופים ל-**commenter** של FastComments.

מנחים רואים פקדי ניהול (נעיצה, הסתרה, חסימה, מחיקה) באופן מוטמע על כל תגובה בשרשור.

#### נעילת גישה ציבורית (מומלץ)

כברירת מחדל, נתוני התגובות של FastComments קריאים לציבור. כל מי שיכול לנחש את ה-URL של שרשור או נקודת קצה של API יכול לצפות בתגובותיו, גם מחוץ ל-Blackboard. עבור דיוני קורס כמעט בוודאי תרצו להגביל את הצפייה לסטודנטים רשומים בלבד.

פתחו את <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">דף התאמת הווידג'ט</a> שלכם וצרו כלל עם **Require SSO To View Comments** מופעל, ואז הגדירו את רמת האבטחה ל-**Secure SSO** כך ששרשורים יטענו רק דרך הפעלת ה-LTI החתומה.

ראו [הגנה על שרשורי תגובות באמצעות Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments) להדרכה המלאה, כולל כיצד להגביל את הכלל לדומיין או דף בודד.

#### היקף שרשורים

FastComments מגדיר את היקף כל שרשור לפי **(מארח Blackboard, מזהה קורס, מזהה resource link)**. שני פריטי FastComments באותו קורס מייצרים שני שרשורים. אותו פריט שהועתק לשני מעטפות קורס (למשל, דרך העתקת קורס) מייצר שני שרשורים, מכיוון ש-Blackboard מנפיק מזהה resource link חדש במהלך ההעתקה. כדי לשמור על שרשור משותף בין העתקי קורס, השתמשו ב-Deep Linking עם URN שרשור מפורש שהוגדר ב-FastComments לפני הפעלת ההעתקה.

#### תקלות ייחודיות ל-Blackboard

**אריח FastComments חסר בתפריט Build Content (Original) או ב-Content Market (Ultra).** מנהל המערכת אישר את הכלי אך השאיר מדיניות מוסדית שחוסמת את ההצבה הרלוונטית. עברו אל **Administrator Panel** > **Integrations** > **LTI Tool Providers**, ערכו את רשומת FastComments, וודאו שגם **Course Content Tool** (Original) וגם **Course Content Tool - allow students** / **Deep Linking content tool** (Ultra) מופעלים. שמרו ורעננו את דף הקורס.

**שגיאת "Tool not configured for this context" או "Tool is not deployed" בהפעלה.** היקף ה-deployment שנרשם במהלך הרישום הדינמי אינו תואם להקשר המוסדי שאליו שייך הקורס. ברשומת ספק הכלים של Blackboard, ודאו שה-**Deployment ID** תואם למה ש-FastComments מציג בדף התצורה LTI 1.3 עבור tenant זה. אם הם שונים, מחקו את ההצבה והריצו רישום דינמי מחדש מ-URL רישום טרי (<a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">קבלו אותו כאן</a>).

**גובה ה-iframe נראה קבוע או שהתוכן נחתך.** חלק מה-tenants של Blackboard מגיעים עם מדיניות Content Security Policy מחמירה שחוסמת את הודעת ה-postMessage המובנית לשינוי גודל iframe של LTI. FastComments פולט גם את הודעת `lti.frameResize` בסגנון Canvas וגם את הודעת `org.imsglobal.lti.frameResize` לפי מפרט IMS כדי למקסם תאימות, אך עקיפת CSP ברמת tenant חוסמת את ה-listener בצד ההורה. בקשו ממנהל המערכת לוודא ש-`*.fastcomments.com` נמצא ברשימת ההיתרים של כלי ה-LTI ושאין כותרת CSP מותאמת שמסננת אירועי postMessage. לאחר מכן שינוי הגודל עובד ללא תצורה נוספת.

**העתקת קורס משכפלת שרשורים.** העתקת קורס של Blackboard מנפיקה מזהי resource link חדשים עבור הצבות LTI, ולכן קורסים מועתקים מתחילים עם שרשורים ריקים. זה צפוי. אם אתם זקוקים לקורס המועתק כדי לרשת את השרשור המקורי, הגדירו Deep Linking עם URN שרשור מפורש לפני ההעתקה, או פנו לתמיכת FastComments למיפוי מזהי שרשורים מחדש בכמות גדולה.

**סטודנט רואה שגיאת Blackboard כללית בהפעלה.** הסיבה היא claim של `email` חסר או לא עדכני. ודאו שמדיניות המוסד עבור FastComments מפעילה את **Role**, **Name** ו-**Email Address** תחת **User Fields to Send**. שמרו, ואז הפעילו שוב בסשן דפדפן טרי.
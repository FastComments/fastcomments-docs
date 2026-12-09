הווידג'ט של FastComments נטען רק בדומיינים הרשומים ב[דף הגדרת הדומיינים](https://fastcomments.com/auth/my-account/configure-domains) של החשבון שלך. הוסף כל דומיין שבו האתר נפתח.

#### דומיינים של סביבות

אתר WP Engine יכול לכלול סביבות Production, Staging ו-Development. לכל סביבה יש דומיין ברירת מחדל בפורמט `environmentname.wpenginepowered.com` ([ניהול אתרים וסביבות](https://wpengine.com/support/environments/)). הוסף את הבאים בדף הגדרת הדומיינים:

- את הדומיינים המותאמים אישית של סביבת ה-production, כגון `example.com` ו-`www.example.com`.
- את הדומיין `environmentname.wpenginepowered.com` של כל סביבת staging או development שבה התוסף פעיל.
- את הדומיין `environmentname.wpenginepowered.com` של ה-production, אם האתר נפתח בדומיין זה לפני שדומיין מותאם אישית מופנה אליו.

#### העתקת סביבות

עותק שנוצר באמצעות `Push to` או `Pull from` ב-User Portal כולל את מסד הנתונים כאשר בוחרים `Full`, או `Custom` עם בחירת טבלאות מסד הנתונים ([העתקת סביבה](https://wpengine.com/support/copy-site/)). מסד הנתונים מכיל את הגדרות התוסף של FastComments ואת הטוקן שמחבר את התוסף לחשבון ה-FastComments שלך. סביבת staging שהועתקה מ-production טוענת את אותם שרשורי תגובות כמו production, מכיוון שהתוסף מזהה כל שרשור לפי מזהה הפוסט ב-WordPress.

החל מגרסה 3.20.0, התוסף מזהה שהאתר פועל בכתובת שונה מזו שאליה הוא היה מחובר. הוא מפסיק לסנכרן תגובות ומשתמשים בסביבה זו ומציג הודעה בממשק הניהול של WordPress עם שלוש אפשרויות:

- `This is a copy`: הסנכרון נשאר כבוי והתגובות לקריאה בלבד בסביבה זו. השתמשו באפשרות זו עבור סביבות staging ו-development.
- `The site moved`: החיבור עובר לכתובת זו והסנכרון מתחדש כאן. האתר בכתובת הישנה מפסיק לסנכרן.
- `This is a new site`: האתר מנותק מ-FastComments וההתקנה מתחילה מחדש. התגובות ב-WordPress נשמרות.

עד שמנהל מערכת יבחר, מבקרים בעותק עדיין יכולים לפרסם תגובות, ותגובות אלה מופיעות באתר ה-production. החריגה היא סביבה שבה WordPress מדווח על סוג סביבה שאינו `production`. שם התגובות לקריאה בלבד עד שתתקבל בחירה. בחרו `This is a copy` לאחר העתקת production לסביבה בפעם הראשונה.

שינוי כתובת ה-WordPress של סביבת ה-production מהדומיין `environmentname.wpenginepowered.com` שלה לדומיין מותאם אישית לאחר שהתוסף חובר הוא גם שינוי כתובת. התגובות ממשיכות לפעול בסביבת ה-production בינתיים. בחרו `The site moved` כדי לחדש את הסנכרון.

כדי להשאיר סביבה מושהית ללא קשר לכתובת שלה, הוסיפו `define('FASTCOMMENTS_SAFE_MODE', true);` ל-`wp-config.php` שלה. הסנכרון נשאר כבוי והתגובות לקריאה בלבד עד שהשורה תוסר.

הגדרות WP Engine כגון אי-הכללות מטמון אינן מועתקות בין סביבות. בדקו את מתג `Alternate cron` בכל סביבה בנפרד.
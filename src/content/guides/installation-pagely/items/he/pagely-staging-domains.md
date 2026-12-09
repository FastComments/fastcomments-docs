הווידג'ט של FastComments נטען רק בדומיינים הרשומים ב[דף הגדרת הדומיינים](https://fastcomments.com/auth/my-account/configure-domains) של החשבון שלך. הוסף כל דומיין שבו האתר נפתח, כולל שמות מארחים לסביבת הייצור, ה-staging והתצוגה המקדימה.

#### כתובות URL לתצוגה מקדימה

אפליקציה ללא דומיין ראשי מוצגת בתת-דומיין של `*.pressdns.com` במצב תצוגה מקדימה, וכל ה-caching מושבת בכתובות URL של תצוגה מקדימה ([Understanding Preview Mode](https://support.pagely.com/hc/en-us/articles/360034968292-Understanding-Preview-Mode)). כדי לבדוק את FastComments בכתובת URL של תצוגה מקדימה, הוסף את שם המארח הזה בדף הגדרת הדומיינים.

#### אתרי Staging

אתר staging של Pagely הוא אפליקציה נפרדת עם דומיין ראשי משלה, בדרך כלל תת-דומיין כמו `staging.example.com` ([Creating a Staging Environment](https://support.pagely.com/hc/en-us/articles/115001622571-Creating-a-Staging-Environment)). הוסף את דומיין ה-staging בדף הגדרת הדומיינים.

[Pagely Sync](https://support.pagely.com/hc/en-us/articles/203115924-Cloning-WordPress-Sites-with-Pagely-Sync) מעתיק גם את הקבצים וגם את מסד הנתונים, ולכן אתר staging שהועתק מסביבת הייצור שומר על הגדרות התוסף של FastComments ועל ה-token שמקשר את התוסף לחשבון ה-FastComments שלך. אתר ה-staging טוען את אותם שרשורי תגובות כמו סביבת הייצור, מכיוון שהתוסף מזהה כל שרשור לפי מזהה הפוסט של WordPress.

החל מגרסה 3.20.0, התוסף מזהה שהאתר פועל בכתובת שונה מזו שאליה הוא היה מחובר. הוא מפסיק לסנכרן תגובות ומשתמשים באתר זה ומציג הודעה בממשק הניהול של WordPress עם שלוש אפשרויות:

- `This is a copy`: הסנכרון נשאר כבוי והתגובות הן לקריאה בלבד באתר זה. השתמש באפשרות זו עבור אתר staging.
- `The site moved`: החיבור עובר לכתובת זו והסנכרון מתחדש כאן. האתר בכתובת הישנה מפסיק לסנכרן.
- `This is a new site`: האתר מנותק מ-FastComments וההגדרה מתחילה מחדש. התגובות ב-WordPress נשמרות.

עד שמנהל יבחר, מבקרים באתר ה-staging עדיין יכולים לפרסם תגובות, ותגובות אלה מופיעות באתר הייצור. החריגה היא אתר שבו WordPress מדווח על סוג סביבה שאינו `production`. שם התגובות הן לקריאה בלבד עד שתיעשה בחירה. בחר `This is a copy` לאחר כל העתקה לכתובת staging חדשה.

כדי להשאיר אתר מושהה ללא קשר לכתובת שלו, הוסף `define('FASTCOMMENTS_SAFE_MODE', true);` ל-`wp-config.php` שלו. הסנכרון נשאר כבוי והתגובות הן לקריאה בלבד עד שהשורה תוסר.

#### כינויי דומיין

אם האתר מגיב בדומיינים נוספים שנוספו ב-Atomic תחת הכרטיסייה `Domains` של האפליקציה ([Adding Domain Aliases in Atomic](https://support.pagely.com/hc/en-us/articles/200237610-Adding-Domain-Aliases-in-Atomic)), כמו `www.example.com`, הוסף גם כל כינוי כזה בדף הגדרת הדומיינים.
הווידג'ט של FastComments נטען רק בדומיינים הרשומים ב[דף הגדרת הדומיינים](https://fastcomments.com/auth/my-account/configure-domains) של החשבון שלך. הוסף כל דומיין שבו האתר נפתח, כולל שמות מארח של production, staging ו-preview.

#### כתובות URL של Preview

אפליקציה ללא דומיין ראשי מוצגת בתת-דומיין של `*.pressdns.com` במצב preview, וכל ה-caching מושבת בכתובות URL של preview ([הבנת מצב Preview](https://support.pagely.com/hc/en-us/articles/360034968292-Understanding-Preview-Mode)). כדי לבדוק את FastComments בכתובת URL של preview, הוסף את שם המארח הזה בדף הגדרת הדומיינים.

#### אתרי Staging

אתר staging של Pagely הוא אפליקציה נפרדת עם דומיין ראשי משלה, בדרך כלל תת-דומיין כמו `staging.example.com` ([יצירת סביבת Staging](https://support.pagely.com/hc/en-us/articles/115001622571-Creating-a-Staging-Environment)). הוסף את דומיין ה-staging בדף הגדרת הדומיינים.

[Pagely Sync](https://support.pagely.com/hc/en-us/articles/203115924-Cloning-WordPress-Sites-with-Pagely-Sync) מעתיק הן את הקבצים והן את מסד הנתונים, ולכן אתר staging שהועתק מ-production שומר על הגדרות התוסף של FastComments. אתר ה-staging משתמש אז באותו חשבון FastComments וטוען את אותם שרשורי תגובות כמו production, מכיוון שהתוסף מזהה כל שרשור לפי מזהה הפוסט של WordPress. תגובות שפורסמו ב-staging מופיעות באתר ה-production. הסר תגובות בדיקה מדף הניהול של FastComments לאחר הבדיקה.

מסד הנתונים המועתק מכיל גם את ה-token שמקשר את התוסף ל-FastComments, ולכן אתר ה-staging מריץ סנכרון תגובות משלו עם אותו חשבון. השבת את התוסף ב-staging כאשר הוא אינו נבדק. השבתתו מסירה את ה-token ממסד הנתונים של ה-staging ועוצרת את הסנכרון שם. היא אינה משנה את אתר ה-production.

#### כינויי דומיין

אם האתר מגיב בדומיינים נוספים שנוספו ב-Atomic תחת הכרטיסייה `Domains` של האפליקציה ([הוספת כינויי דומיין ב-Atomic](https://support.pagely.com/hc/en-us/articles/200237610-Adding-Domain-Aliases-in-Atomic)), כמו `www.example.com`, הוסף גם כל כינוי כזה בדף הגדרת הדומיינים.
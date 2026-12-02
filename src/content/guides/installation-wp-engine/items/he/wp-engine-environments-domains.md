הווידג'ט של FastComments נטען רק בדומיינים הרשומים ב[דף הגדרת הדומיינים](https://fastcomments.com/auth/my-account/configure-domains) של החשבון שלך. הוסף כל דומיין שבו האתר נפתח.

#### דומיינים של סביבות

אתר WP Engine יכול לכלול סביבות Production, Staging ו-Development. לכל סביבה יש דומיין ברירת מחדל בפורמט `environmentname.wpenginepowered.com` ([ניהול אתרים וסביבות](https://wpengine.com/support/environments/)). הוסף את הבאים בדף הגדרת הדומיינים:

- את הדומיינים המותאמים אישית של סביבת ה-production, כגון `example.com` ו-`www.example.com`.
- את הדומיין `environmentname.wpenginepowered.com` של כל סביבת staging או development שבה התוסף פעיל.
- את הדומיין `environmentname.wpenginepowered.com` של ה-production, אם האתר נפתח בדומיין זה לפני שדומיין מותאם אישית מופנה אליו.

#### העתקת סביבות

עותק שנעשה באמצעות `Push to` או `Pull from` ב-User Portal כולל את מסד הנתונים כאשר בוחרים ב-`Full`, או ב-`Custom` עם בחירת טבלאות מסד הנתונים ([העתקת סביבה](https://wpengine.com/support/copy-site/)). מסד הנתונים מכיל את הגדרות התוסף של FastComments, ולכן סביבת staging שהועתקה מה-production משתמשת באותו חשבון FastComments וטוענת את אותם שרשורי תגובות כמו ה-production, מכיוון שהתוסף מזהה כל שרשור לפי מזהה הפוסט של WordPress. תגובות שפורסמו ב-staging מופיעות באתר ה-production. הסר תגובות בדיקה מדף הפיקוח של FastComments לאחר הבדיקה.

מסד הנתונים המועתק מכיל גם את ה-token שמקשר את התוסף ל-FastComments, ולכן העותק מבצע סנכרון תגובות משלו עם אותו חשבון. השבת את התוסף בסביבות staging ו-development כאשר אין בודקים אותן. השבתתו מסירה את ה-token ממסד הנתונים של אותה סביבה ועוצרת את הסנכרון שם. היא אינה משנה את אתר ה-production.

הגדרות WP Engine כגון אי-הכללות מטמון אינן מועתקות בין סביבות. בדוק את מתג `Alternate cron` בכל סביבה בנפרד.
1. הוסיפו את התוסף של FastComments לתיקיית `/plugins` במאגר ה-GitHub של wpcomvip של האפליקציה, כפי שמתואר ב-[Add the Plugin to the Repository](#wordpress-vip-add-plugin).
2. הפעילו אותו על ידי הוספת `wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );` אל `/client-mu-plugins/plugin-loader.php`.
3. כדי למנוע מעותקים של מסד הנתונים של הייצור לפרסם לשרשורי תגובות בייצור, הגדירו את `FASTCOMMENTS_SAFE_MODE` עבור סביבות שאינן ייצור ב-`/vip-config/vip-config.php`, כפי שמתואר ב-[Environments and Data Sync](#wordpress-vip-environments).
4. מזגו את השינויים לענף שמבצע פריסה לסביבה שאינה ייצור, בדקו אותם, ולאחר מכן מזגו אותם לענף שמבצע פריסה לייצור.
5. בניהול ה-WordPress של סביבת הייצור, לחצו על `FastComments` בתפריט והשלימו את ההתקנה.
6. הוסיפו את הדומיינים של האתר ב-[דף הגדרת הדומיינים](https://fastcomments.com/auth/my-account/configure-domains).
7. נקו את מטמון העמודים של פוסטים שאמורים להציג את מקטע התגובות החדש באופן מיידי. עמודים אחרים מתעדכנים כאשר רשומת המטמון שלהם פגה, לאחר 30 דקות כברירת מחדל.
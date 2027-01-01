WordPress VIP ממליצה להפעיל תוספים בקוד. תוסף שאינו מופעל בקוד ניתן להפעלה במסך `Plugins` של ממשק הניהול של WordPress.

#### הפעלה בקוד

הוסיפו את השורה הבאה ל-`/client-mu-plugins/plugin-loader.php` ובצעו commit לאותו branch שבו נמצא התוסף:

[inline-code-attrs-start title = '/client-mu-plugins/plugin-loader.php'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );
[inline-code-end]

נדרש הנתיב לקובץ הראשי. `wpcom_vip_load_plugin( 'fastcomments' )` מחפש את `fastcomments/fastcomments.php` או `fastcomments/plugin.php`, ולתוסף אין אף אחד מהקבצים הללו.

לאחר ה-deployment, המסך `Plugins` מציג את FastComments כמופעל באמצעות קוד, ללא קישורי `Activate` ו-`Deactivate`.

הוקים של הפעלה אינם רצים עבור תוספים המופעלים בקוד ([Activate a plugin through code](https://docs.wpvip.com/plugins/activate-plugins-through-code/)). התוסף של FastComments אינו תלוי בהוק ההפעלה שלו. הוא יוצר את טבלאות מסד הנתונים שלו ומתזמן את אירוע הסנכרון שלו בבקשת ה-WordPress הראשונה לאחר טעינתו, ולכן אין צורך להפעיל אותו קודם במסך `Plugins`.

#### הפעלה במסך ה-Plugins

ללא השורה ב-`plugin-loader.php`, עברו ל-`Plugins` בממשק הניהול של WordPress בכל סביבה ולחצו על `Activate` מתחת ל-FastComments. הפעלה זו נשמרת במסד הנתונים של הסביבה, ולכן סנכרון נתונים מסביבה אחרת ידרוס אותה.

#### Multisite

תוסף הנטען באמצעות `wpcom_vip_load_plugin()` פעיל בכל אתר ברשת multisite. כל אתר מתחבר ל-FastComments בנפרד, ואתר לא יוצר קשר עם FastComments עד שמנהל פותח את הגדרת FastComments בו. אתרים שאינם מחוברים ממשיכים להשתמש במערכת התגובות של WordPress.

כדי לטעון את התוסף רק באתרים נבחרים, בדקו את מזהה האתר:

[inline-code-attrs-start title = 'טעינת התוסף באתרי רשת נבחרים'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
if ( in_array( get_current_blog_id(), array( 2, 5 ), true ) ) {
    wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );
}
[inline-code-end]
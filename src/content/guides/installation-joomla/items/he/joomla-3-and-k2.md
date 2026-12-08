אתרים שעדיין מריצים Joomla 3.9 או 3.10 משתמשים בחבילה נפרדת, FastComments for Joomla 3. יש לה את אותן תכונות, הגדרות ומזהי ת'רידים כמו לחבילה עבור Joomla 4.4 ומעלה, והיא גם מחליפה את התגובות המובנות של K2 בפריטי K2.

היא דורשת Joomla 3.9 או 3.10 ו-PHP 5.6 ומעלה. K2 הוא אופציונלי.

## התקנת חבילת Joomla 3

1. הורידו את `pkg_fastcomments-joomla3-<version>.zip` מ[מהדורת Joomla 3 האחרונה](https://github.com/FastComments/fastcomments-joomla-legacy/releases/latest).
2. בממשק הניהול של Joomla, עברו אל `Extensions > Manage > Install` והעלו את קובץ ה-ZIP.
3. עקבו אחר הקישור בהודעת האישור אל ההגדרות של **Content - FastComments**, הזינו את ה-Tenant ID שלכם ושמרו.

החבילה מתקינה את התוסף **Content - FastComments**, תוסף **K2 - FastComments**, ואת אותם ארבעה מודולים. שני התוספים מופעלים בעת ההתקנה. גרסאות חדשות מופיעות תחת `Extensions > Manage > Update`.

## פריטי K2

כאשר K2 מותקן, FastComments מוצג במקום התגובות המובנות של K2 בכל פריט K2, ומספרי תגובות מוצגים ברשימות של K2. תוסף ה-K2 משתמש בהגדרות של **Content - FastComments**, ומציית לאפשרויות ה-**Comments** של K2 עצמו עבור כל קטגוריה ופריט: פריט שהתגובות בו כבויות לא יקבל וידג'ט ולא מספר תגובות. סנכרון עמודים ואימיילים של מחברים עובדים עבור פריטי K2 כפי שהם עובדים עבור מאמרים.

הכרטיסייה **K2** של **Content - FastComments** קובעת את מזהה הת'ריד של כל פריט. **Item ID**, ברירת המחדל, קוראת לת'ריד על שם מזהה הפריט הגולמי של K2, למשל `9263`. תוספי ה-Disqus וה-JComments עבור K2 משתמשים באותו מזהה. **k2-item-ID** קוראת לו במקום זאת `k2-item-9263`.

## העברת תגובות K2 מ-Disqus

אם פריטי ה-K2 שלכם השתמשו בתוסף Disqus, השאירו את **K2 Thread Identifier** על **Item ID**. לאחר מכן ייבאו את קובץ הייצוא של Disqus תחת [Import](https://fastcomments.com/auth/my-account/manage-data/import) בחשבון ה-FastComments שלכם וסמנו **Use Disqus Identifiers instead of page URLs**. כל פריט K2 יציג אז את תגובות ה-Disqus הישנות שלו.

## שדרוג ל-Joomla 4.4 ומעלה

חבילת Joomla 3 ממשיכה לעבוד לאחר שדרוג הליבה של האתר ל-Joomla 4.4, ו-Joomla אז מציעה את החבילה עבור Joomla 4.4 ומעלה תחת `System > Update > Extensions`. ניתן גם [להוריד אותה](https://github.com/FastComments/fastcomments-joomla/releases/latest) ולהתקין אותה מעל חבילת Joomla 3. היא שומרת על הגדרות התוספים, והמאמרים שומרים על מזהי הת'ריד והתגובות שלהם.

<sup>שימו לב!</sup> K2 רץ על Joomla 3 בלבד, ולכן פריטי K2 זקוקים לבית חדש, כגון מאמרי Joomla, לפני השדרוג. כדי לשמר את התגובות של פריט לאחר העברתו, הגדירו את **Thread Identifier** של המאמר החדש למזהה הישן של הפריט.

קוד המקור והמהדורות נמצאים ב-[github.com/FastComments/fastcomments-joomla-legacy](https://github.com/FastComments/fastcomments-joomla-legacy).
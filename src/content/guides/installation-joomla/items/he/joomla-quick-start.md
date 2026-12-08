זוהי גרסת "קצר ולעניין" של הוראות ההתקנה עבור Joomla.

1. הורידו את `pkg_fastcomments-<version>.zip` מה[מהדורה האחרונה](https://github.com/FastComments/fastcomments-joomla/releases/latest).
2. במנהל המערכת של Joomla, עברו אל `System > Install > Extensions` והעלו את קובץ ה-ZIP.
3. עקבו אחר הקישור בהודעת האישור אל הגדרות התוסף. התוסף מופעל בעת ההתקנה.
4. הזינו את מזהה ה-Tenant שלכם מ-[Settings > API/SSO](https://fastcomments.com/auth/my-account/api) ([EU](https://eu.fastcomments.com/auth/my-account/api)) ושמרו.
5. פתחו כל מאמר באתר שלכם. התגובות יופיעו מתחת לתוכן.

כדי להחתים משתמשי Joomla לתוך התגובות, הזינו גם את ה-API Secret שלכם והגדירו את **SSO Mode** ל-**Secure**. החבילה מתקינה גם ארבעה מודולים (Widget, Recent Comments, Recent Discussions ו-Top Pages) שניתן למקם בכל מיקום בתבנית.

קוד המקור והמהדורות זמינים בכתובת [github.com/FastComments/fastcomments-joomla](https://github.com/FastComments/fastcomments-joomla).
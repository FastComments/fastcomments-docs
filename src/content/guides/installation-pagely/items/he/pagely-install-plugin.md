בלוח הניהול של WordPress, עברו אל `Plugins > Add Plugin`, חפשו `FastComments`, לחצו על `Install Now`, ולאחר מכן על `Activate`. ניתן גם להוריד את התוסף מ-[wordpress.org](https://wordpress.org/plugins/fastcomments/) ולהעלות אותו באמצעות `Plugins > Add Plugin > Upload Plugin`.

לאחר ההפעלה, לחצו על `FastComments` בתפריט הניהול. תהליך ההגדרה שואל האם החשבון שלכם נמצא באיחוד האירופי, מקשר את האתר לחשבון FastComments, ויכול להעלות את התגובות הקיימות של WordPress באתר. השאירו את דף ההגדרה פתוח עד לסיום ההעלאה. כל שלב בהגדרה, וכן ניהול תגובות, התראות ו-SSO, מתוארים ב-[מדריך WordPress](/guide-installation-wordpress.html).

#### מדיניות תוספים של Pagely

FastComments אינו נמצא ב-[רשימת התוספים האסורים](https://support.pagely.com/hc/en-us/articles/201255990-Which-Plugins-and-Themes-Are-Allowed) של Pagely.

Pagely [מעדכנת תוספי WordPress באופן אוטומטי](https://support.pagely.com/hc/en-us/articles/200237360-How-Does-Pagely-Handle-WordPress-Core-Plugin-Updates), ולכן מהדורות חדשות של תוסף FastComments מותקנות ללא עדכונים ידניים.

#### דרישות רשת

כל התקשורת בין התוסף ל-FastComments היא HTTPS יוצא משרת ה-WordPress אל `fastcomments.com`, או `eu.fastcomments.com` עבור חשבונות באיחוד האירופי. תגובות מסונכרנות בחזרה ל-WordPress באמצעות דגימה (polling) של שרת ה-WordPress מ-FastComments, ולכן FastComments אינו פותח חיבורים נכנסים לאתר. Pagely דורשת פנייה לתמיכה והוספת כתובת IP לרשימת ההיתרים ב-WAF שלה רק עבור [חיבורים נכנסים ממערכות חיצוניות](https://support.pagely.com/hc/en-us/articles/25637195445019-Does-Pagely-Support-Custom-Scripts-Using-API-Connections-to-Connect-to-Our-External-CRM), ולכן אין צורך בפנייה לתמיכה של Pagely עבור FastComments.
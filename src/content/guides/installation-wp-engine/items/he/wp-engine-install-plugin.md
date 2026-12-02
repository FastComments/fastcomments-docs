בלוח הניהול של WordPress, עברו אל `Plugins > Add Plugin`, חפשו `FastComments`, לחצו על `Install Now`, ולאחר מכן על `Activate`. ניתן גם להוריד את התוסף מ-[wordpress.org](https://wordpress.org/plugins/fastcomments/) ולהעלות אותו באמצעות `Plugins > Add Plugin > Upload Plugin`.

לאחר ההפעלה, לחצו על `FastComments` בתפריט הניהול. תהליך ההתקנה שואל האם החשבון שלכם נמצא באיחוד האירופי, מקשר את האתר לחשבון FastComments, ויכול להעלות את התגובות הקיימות של WordPress באתר. השאירו את דף ההתקנה פתוח עד לסיום ההעלאה. כל שלב בהתקנה, וכן ניהול תגובות, התראות ו-SSO, מתוארים ב-[מדריך WordPress](/guide-installation-wordpress.html).

#### מדיניות תוספים של WP Engine

FastComments אינו מופיע ב-[רשימת התוספים האסורים](https://wpengine.com/support/disallowed-plugins/) של WP Engine. WP Engine מציינת כי רשימה זו היא המקור היחיד לאמת לגבי תוספים אסורים.

#### דרישות רשת

כל התקשורת בין התוסף ל-FastComments היא HTTPS יוצא משרת ה-WordPress אל `fastcomments.com`, או `eu.fastcomments.com` עבור חשבונות באיחוד האירופי. תגובות מסונכרנות בחזרה ל-WordPress באמצעות polling של שרת ה-WordPress אל FastComments, כך ש-FastComments אינו פותח חיבורים נכנסים אל האתר.

דף ההתקנה של התוסף קורא לנתיבי REST API הזמינים למנהלים בלבד באתר תחת `/wp-json/fastcomments/v1/api/`, המבוקשים בפורמט `/index.php?rest_route=/fastcomments/v1/api/...`. נתיבים אלה מקבלים בקשות רק ממנהלים מחוברים.
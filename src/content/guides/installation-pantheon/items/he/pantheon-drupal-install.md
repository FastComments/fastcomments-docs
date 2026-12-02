מודול FastComments מפורסם בכתובת [drupal.org/project/fcom](https://www.drupal.org/project/fcom). הוא תומך ב-Drupal 10 ו-11 ודורש PHP 8.1 ומעלה. חבילת ה-Composer היא `drupal/fcom` ושם המכונה של המודול הוא `fastcomments`. הוא תלוי רק במודולי הליבה `user` ו-`field`.

#### הוספת המודול עם Integrated Composer

אתרי Drupal ב-upstream של `drupal-composer-managed` ב-Pantheon משתמשים ב-Integrated Composer. Pantheon מריץ `composer install` כאשר קוד נדחף, תוך שימוש ב-`composer.lock` המוגש, ולכן רק `composer.json` ו-`composer.lock` מוגשים. התקנת מודולים מממשק הניהול של Drupal אינה מעדכנת את `composer.json`, ומודולים שנוספים בדרך זו מוסרים בבנייה הבאה.

1. בלוח הבקרה של האתר ב-Pantheon, פתחו את הכרטיסייה `Dev`, בחרו `Code`, והגדירו את מצב החיבור ל-`Git`.
2. לחצו על `Clone with Git` והריצו את פקודת השיבוט בטרמינל.
3. בשיבוט, הוסיפו את המודול ודחפו את השינוי:

[inline-code-attrs-start title = 'הוספת מודול FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
composer install
composer require drupal/fcom
git add composer.json composer.lock
git commit -m "Add FastComments module"
git push origin master
[inline-code-end]

סביבת ה-Dev עוקבת אחר הענף `master`. Pantheon מריץ את Composer ומפרסם את השינוי ל-Dev.

#### הפעלה והגדרה ב-Dev

הפעילו את המודול באמצעות Terminus, או מ-`Extend` (`/admin/modules`) באתר ה-Dev:

[inline-code-attrs-start title = 'הפעלת המודול ב-Dev'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus drush <site>.dev -- en fastcomments -y
[inline-code-end]

הגדירו את מזהה ה-Tenant, את סוד ה-API ואת מצב ה-SSO ב-`Administration > Configuration > Content > FastComments` (`/admin/config/content/fastcomments`), והוסיפו את השדה `FastComments` לסוגי תוכן. שלבים אלה, וכן האפשרויות לאחסון סוד ה-API מחוץ למסד הנתונים, מתוארים ב-[מדריך Drupal](/guide-installation-drupal.html).

#### פריסה ל-Test ול-Live

1. פתחו את הכרטיסייה `Test`, בחרו `Deploys`, ולחצו על `Deploy Code from Development to Test Environment`.
2. פתחו את הכרטיסייה `Live`, בחרו `Deploys`, ולחצו על `Deploy Code from Test to Live Environment`.

פריסה מעבירה קוד בלבד. מצב המודול והגדרות המודול נשמרים במסד הנתונים של כל סביבה. הפעילו והגדירו את המודול ב-Test וב-Live, או פרסו את ההגדרות באמצעות תהליך ניהול ההגדרות שלכם:

[inline-code-attrs-start title = 'הפעלת המודול ב-Live'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus env:deploy <site>.test
terminus env:deploy <site>.live
terminus drush <site>.live -- en fastcomments -y
[inline-code-end]

#### Cron

המודול אינו משתמש ב-cron של Drupal, ולכן ה-cron השעתי של Pantheon אינו משפיע עליו. הווידג'ט טוען תגובות מ-FastComments בדפדפן כאשר עמוד נצפה.

#### כתובת Webhook

עמוד ההגדרות של המודול מציג כתובת webhook (`/fastcomments/webhook`) להגדרה ב-[עמוד ה-webhooks של FastComments](https://fastcomments.com/auth/my-account/manage-data/webhooks) עבור מיילי התראה על תגובות. הכתובת נבנית מהדומיין של הסביבה בה נפתח עמוד ההגדרות. פתחו את עמוד ההגדרות ב-Live עם הדומיין המותאם אישית של האתר, כך שה-webhook יצביע ל-Live ולא לדומיין `pantheonsite.io`.
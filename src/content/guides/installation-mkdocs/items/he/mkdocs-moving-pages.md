שרשור התגובות של דף מזוהה לפי ה-[urlId](/guide-customizations-and-configuration.html#url-id) שלו, אותו התבניות במדריך זה מייצרות מהנתיב של הדף. שינוי הכותרת של דף או הדומיין של האתר אינו משפיע על השרשור שלו.

הנתיב משתנה כאשר משנים שם או מעבירים את קובץ ה-Markdown, או כאשר משנים את ההגדרה `use_directory_urls`. הדף אז טוען שרשור חדש וריק. התגובות הקיימות נשמרות תחת הנתיב הקודם.

כדי לשמר את השרשור בעת העברת דף, הגדירו `comments_id` ב-front matter של הדף שהועבר לנתיב הקודם שלו:

[inline-code-attrs-start title = 'Front Matter של דף שהועבר'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
comments_id: /guide/install/
---
[inline-code-end]

הערך חייב להתאים בדיוק ל-`urlId` הקודם, כולל הלוכסנים בתחילת ובסוף. עבור דף שנוצר מ-`docs/guide/install.md`, הערך הוא `/guide/install/`. אם `use_directory_urls` הוא `false`, הערך הוא `/guide/install.html`.

`comments_id` הוא מאפיין שמוגדר על ידי התבניות במדריך זה ואינו הגדרה של MkDocs. שני דפים עם אותו `comments_id` מציגים את אותו שרשור.
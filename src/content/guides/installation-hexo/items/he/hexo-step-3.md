הסקריפטים נטענים כאשר Hexo מתחיל לרוץ. אם `hexo server` כבר פועל, עצרו אותו והפעילו אותו מחדש כדי שהוא יטען את `scripts/fastcomments.js`:

[inline-code-attrs-start title = 'הפעלת השרת המקומי'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo server
[inline-code-end]

פתחו פוסט בכתובת `http://localhost:4000/` כדי לוודא שווידג'ט התגובות מופיע מתחת לתוכן הפוסט.

כאשר הווידג'ט מופיע כצפוי, צרו ופרסמו את האתר באמצעות תהליך העבודה הרגיל שלכם, למשל:

[inline-code-attrs-start title = 'יצירה ופריסה'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo clean
hexo generate
hexo deploy
[inline-code-end]

`hexo clean` מסיר את קובץ המטמון ואת הקבצים שנוצרו קודם לכן, כך שכל הפוסטים ייווצרו מחדש עם הסקריפט החדש.
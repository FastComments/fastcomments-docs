מדריך זה מוסיף את ווידג'ט התגובות החיות של FastComments לאתר שתוכנו מנוהל ב-Strapi. Strapi הוא CMS חסר-ראש (headless) ואינו מרנדר דפים, ולכן הווידג'ט מתווסף לאפליקציית ה-frontend שמרנדרת את הרשומות של Strapi. כל שרשור תגובות מזוהה לפי ה-`documentId` של הרשומה, כך שהשרשור נשאר מחובר לרשומה גם כאשר ה-slug או ה-URL שלה משתנים.

Strapi אינו כולל מערכת תגובות למבקרי האתר. ב-Strapi Marketplace מופיעים תוספים של צד שלישי לכך, כמו Comments (`strapi-plugin-comments`, המתוחזק על ידי Sensinum), השומר תגובות כסוגי תוכן במסד הנתונים של Strapi. FastComments מאחסן תגובות בשרתי FastComments ואינו דורש תוסף Strapi.

המדריך דורש חשבון FastComments. [ניתן ליצור חשבון כאן.](https://fastcomments.com/auth/tenant-signup?packageId=flex)
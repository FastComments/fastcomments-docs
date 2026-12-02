ב-Strapi 5, מסמך מקבץ את גרסאות הטיוטה והפרסום של רשומה עבור כל לוקאל, וה-REST API מזהה מסמך לפי ה-`documentId` שלו. שימוש ב-`documentId` כמזהה השרשור של FastComments שומר על התגובות מחוברות לרשומה גם כאשר ה-slug, הכותרת או ה-URL שלה משתנים.

ה-frontend בדרך כלל טוען רשומה לפי ה-slug שלה. הדוגמאות במדריך זה משתמשות בסוג אוסף עם מזהה API בצורת רבים `articles` ובשדה `slug`. החליפו אותם בשמות של סוג התוכן והשדה שלכם.

[inline-code-attrs-start title = 'מציאת רשומה לפי Slug'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
GET /api/articles?filters[slug][$eq]=hello-world
[inline-code-end]

התשובה מכילה את הרשומות התואמות במערך `data`. כל רשומה כוללת את ה-`documentId` שלה:

[inline-code-attrs-start title = 'תשובה'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{
  "data": [
    {
      "id": 12,
      "documentId": "znrlzntu9ei5onjvwfaalu2v",
      "title": "Hello World",
      "slug": "hello-world"
    }
  ],
  "meta": {
    "pagination": { "page": 1, "pageSize": 25, "pageCount": 1, "total": 1 }
  }
}
[inline-code-end]

השתמשו ב-`data[0].documentId` כמזהה השרשור. אל תשתמשו ב-`id` המספרי: ב-Strapi 5 הוא שונה בין הלוקאלים של אותו מסמך.

#### גישה ל-REST API

סוגי תוכן הם פרטיים כברירת מחדל. כדי לאפשר ל-frontend לקרוא רשומות, בצעו אחת מהפעולות הבאות:

- בפאנל הניהול, פתחו את Users & Permissions plugin > Roles, ערכו את התפקיד Public, הפעילו את הפעולה `find` עבור סוג התוכן, ולחצו על Save.
- צרו טוקן לקריאה בלבד ב-Settings > Global settings > API Tokens ושלחו אותו בכותרת `Authorization: Bearer <token>`. שלחו את הטוקן רק מקוד בצד השרת כדי שלא ייחשף לדפדפנים.

#### תוכן מפורסם ולוקאלים

ה-REST API מחזיר את הגרסה המפורסמת של מסמכים אלא אם הבקשה מגדירה `status=draft`. ה-`documentId` זהה עבור הטיוטה והגרסה המפורסמת.

כל הלוקאלים של מסמך חולקים `documentId` אחד, ולכן כל לוקאל של רשומה מציג את אותו שרשור תגובות. כדי לשמור על שרשור נפרד לכל לוקאל, שלבו את שני הערכים, למשל `documentId + '-' + locale`.

#### Strapi 4

ב-Strapi 4, תשובת ה-REST API אינה כוללת `documentId`. לכל רשומה יש `id` מספרי והשדות שלה מקוננים תחת `attributes`. השתמשו ב-`data[0].id` כמזהה השרשור וקראו שדות מ-`data[0].attributes`.
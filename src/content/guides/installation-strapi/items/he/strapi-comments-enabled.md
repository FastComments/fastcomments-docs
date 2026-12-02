שדה מסוג Boolean בסוג התוכן מאפשר לעורכים לכבות תגובות עבור פריטים בודדים. ה-frontend קורא את השדה ומציג את הווידג'ט רק כאשר תגובות מופעלות.

#### הוספת השדה ב-Content-Type Builder

ה-Content-Type Builder זמין רק כאשר Strapi פועל במצב פיתוח (development mode).

1. פתחו את ה-Content-Type Builder ובחרו את סוג האוסף, לדוגמה Article.
2. לחצו על Add another field ובחרו Boolean.
3. הזינו `commentsEnabled` כשם השדה. בהגדרות המתקדמות, הגדירו את ערך ברירת המחדל ל-`true`.
4. לחצו על Finish, ולאחר מכן על Save.

ה-Content-Type Builder כותב את השדה לקובץ `schema.json` של סוג התוכן, לדוגמה `src/api/article/content-types/article/schema.json`. ניתן גם להוסיף את המאפיין ישירות לקובץ זה:

[inline-code-attrs-start title = 'מאפיין ב-schema.json'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
"attributes": {
  "commentsEnabled": {
    "type": "boolean",
    "default": true
  }
}
[inline-code-end]

#### בדיקת השדה ב-Frontend

ה-REST API מחזיר את השדה יחד עם שאר השדות של הפריט. בדף ה-Next.js משלב 2, הציגו את הרכיב `FastComments` רק כאשר השדה אינו `false`:

[inline-code-attrs-start title = 'רינדור מותנה'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{article.commentsEnabled !== false && (
    <FastComments
        key={article.documentId}
        tenantId="demo"
        urlId={article.documentId}
        url={`https://example.com/articles/${slug}`}
    />
)}
[inline-code-end]

אם אתם מחוברים ל-FastComments, קטע הקוד לעיל מכיל את מזהה ה-tenant שלכם. אחרת, החליפו את `demo` במזהה ה-tenant שלכם.

הבדיקה משתמשת ב-`!== false` כך שפריטים ללא ערך בשדה, כגון פריטים שנוצרו לפני הוספת השדה, עדיין יציגו תגובות.

הסתרת הווידג'ט אינה מוחקת את התגובות הקיימות של הפריט. הן יוצגו שוב כאשר השדה יוחזר ל-`true`.
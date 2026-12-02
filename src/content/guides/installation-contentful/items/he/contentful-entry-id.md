לכל רשומה ב-Contentful יש מזהה ייחודי במאפיין `sys.id` שלה. המאפיינים `sys` של Contentful אינם ניתנים לעריכה, ולכן המזהה נשאר זהה גם כאשר עורך משנה את ה-slug, הכותרת או כל שדה אחר של הרשומה. העברת `sys.id` ל-FastComments בתור `urlId` שומרת על שרשור התגובות של הרשומה מחובר אליה גם כאשר ה-slug שלה או מבנה ה-URL של האתר משתנים.

הדוגמאות במדריך זה משתמשות בספריית ה-JavaScript של Contentful, `contentful`, הפועלת ב-Node.js ובדפדפן:

[inline-code-attrs-start title = 'התקנת ספריית Contentful'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install contentful
[inline-code-end]

המודול הבא יוצר לקוח ל-Content Delivery API ומאתר רשומה של פוסט בבלוג לפי ה-slug שלה. הוא מניח סוג תוכן עם המזהה `blogPost` שיש לו שדה `slug`. מזהה ה-space ואסימון הגישה ל-Content Delivery API נקראים ממשתני סביבה.

[inline-code-attrs-start title = 'lib/contentful.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import * as contentful from 'contentful';

const client = contentful.createClient({
    space: process.env.CONTENTFUL_SPACE_ID,
    accessToken: process.env.CONTENTFUL_ACCESS_TOKEN,
});

export async function getPostBySlug(slug) {
    const entries = await client.getEntries({
        content_type: 'blogPost',
        'fields.slug': slug,
        limit: 1,
    });
    return entries.items[0];
}
[inline-code-end]

הפונקציה `getEntries` מחזירה אוסף שבו המערך `items` מכיל את הרשומות התואמות. לכל רשומה יש אובייקט `sys`, המכיל את המזהה, ואובייקט `fields` עם הערכים של שדות סוג התוכן. עבור הרשומה שהוחזרה למעלה, מזהה שרשור התגובות הוא `entry.sys.id`, למשל `5PeGS2SoZGSa4GuiQsigQu`.

דרישות של ה-Content Delivery API החלות על שאילתה זו:

- `content_type` נדרש בכל פעם שהשאילתה מסננת לפי `fields`.
- מסנן השוויון `'fields.slug': slug` אינו עובד על שדות טקסט ארוך (מסוג API `Text`). שדה ה-slug חייב להיות שדה טקסט קצר (מסוג API `Symbol`).
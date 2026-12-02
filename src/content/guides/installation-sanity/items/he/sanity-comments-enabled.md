שדה בוליאני בסוג המסמך מאפשר לעורכים לכבות תגובות עבור מסמכים בודדים. ה-frontend קורא את השדה ומציג את הווידג'ט רק כאשר התגובות מופעלות.

#### הוספת השדה לסכימה

הוסיפו שדה `commentsEnabled` לסכימה של סוג המסמך בפרויקט ה-Studio שלכם:

[inline-code-attrs-start title = 'schemaTypes/post.ts'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { defineField, defineType } from 'sanity';

export const post = defineType({
    name: 'post',
    title: 'Post',
    type: 'document',
    fields: [
        // existing fields such as title and slug
        defineField({
            name: 'commentsEnabled',
            title: 'Comments enabled',
            type: 'boolean',
            initialValue: true
        })
    ]
});
[inline-code-end]

`initialValue` מגדיר את השדה ל-`true` במסמכים שנוצרים ב-Studio לאחר הוספת השדה. מסמכים קיימים אינם מכילים את המפתח `commentsEnabled` עד שעורך מגדיר את השדה, ו-GROQ מחזיר `null` עבור המפתח החסר.

#### בדיקת השדה ב-frontend

הוסיפו את השדה לפרויקציית ה-GROQ:

[inline-code-attrs-start title = 'GROQ Query'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const POST_QUERY = '*[_type == "post" && slug.current == $slug][0]{_id, title, commentsEnabled}';
[inline-code-end]

בדף ה-Next.js משלב 2, הציגו את הרכיב `FastComments` רק כאשר השדה אינו `false`:

[inline-code-attrs-start title = 'Conditional Rendering'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{post.commentsEnabled !== false && (
    <FastComments
        key={post._id}
        tenantId="demo"
        urlId={post._id}
        url={`https://example.com/posts/${slug}`}
    />
)}
[inline-code-end]

אם אתם מחוברים ל-FastComments, קטע הקוד למעלה מכיל את מזהה ה-tenant שלכם. אחרת, החליפו את `demo` במזהה ה-tenant שלכם.

הבדיקה משתמשת ב-`!== false` כך שמסמכים ללא ערך לשדה עדיין יציגו תגובות. כדי להסתיר תגובות במסמכים ללא ערך במקום זאת, השתמשו ב-`post.commentsEnabled === true`.

הסתרת הווידג'ט אינה מוחקת את התגובות הקיימות של המסמך. הן יוצגו שוב כאשר השדה יוגדר בחזרה ל-`true`.
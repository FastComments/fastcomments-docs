לכל מסמך Sanity יש `_id`, ולא ניתן לשנות את המזהה לאחר יצירת המסמך. שימוש ב-`_id` כמזהה השרשור של FastComments מבטיח שהתגובות יישארו מחוברות למסמך גם כאשר ה-slug, הכותרת או ה-URL שלו משתנים.

בדרך כלל ה-frontend טוען מסמך לפי ה-slug שלו. הדוגמאות במדריך זה משתמשות בסוג מסמך בשם `post` עם שדה `slug`. החליפו אותם בשמות של סוג המסמך והשדה שלכם.

צרו לקוח (client) עם `@sanity/client`, למשל ב-`sanity/client.ts`. החליפו את מזהה הפרויקט וה-dataset בערכים של פרויקט ה-Sanity שלכם:

[inline-code-attrs-start title = 'sanity/client.ts'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createClient } from '@sanity/client';

export const client = createClient({
    projectId: 'your-project-id',
    dataset: 'production',
    useCdn: true,
    apiVersion: '2025-02-19'
});
[inline-code-end]

שאלו את המסמך לפי ה-slug ובחרו את ה-`_id` שלו באמצעות GROQ:

[inline-code-attrs-start title = 'Fetch a Post by Slug'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const post = await client.fetch(
    '*[_type == "post" && slug.current == $slug][0]{_id, title}',
    { slug: 'hello-world' }
);
// post._id is the thread ID, for example "ecfef291-60f0-4609-bbfc-263d11a48c43"
[inline-code-end]

#### טיוטות וה-`_id` המפורסם

Sanity שומר טיוטה שלא פורסמה כמסמך נפרד, שהמזהה שלו הוא המזהה המפורסם עם הקידומת `drafts.`, למשל `drafts.ecfef291-60f0-4609-bbfc-263d11a48c43`. ה-`_id` של המסמך המפורסם אינו כולל קידומת. ה-frontend חייב להשתמש ב-`_id` המפורסם כדי שהטיוטה והעמוד המפורסם יציגו את אותו שרשור.

- עם גרסת API `2025-02-19` ואילך, שאילתות משתמשות כברירת מחדל ב-perspective של `published` ומחזירות רק מסמכים מפורסמים, ולכן ל-`_id` אין קידומת.
- עם ה-perspective של `drafts`, המשמש לתצוגות מקדימות, ה-`_id` הוא המזהה המפורסם ומזהה הטיוטה נמצא ב-`_originalId`.
- עם ה-perspective של `raw`, שהוא ברירת המחדל לגרסאות API שלפני `2025-02-19`, שאילתה מאומתת יכולה להחזיר מסמכי טיוטה לצד מסמכים מפורסמים. הגדירו `perspective: 'published'` ב-`createClient`, או הסירו את הקידומת `drafts.` מה-`_id` לפני שאתם מעבירים אותו ל-FastComments.
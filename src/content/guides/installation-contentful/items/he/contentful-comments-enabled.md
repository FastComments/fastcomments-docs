כדי לאפשר לעורכים להפעיל או לכבות תגובות עבור פריטים בודדים, הוסיפו שדה בוליאני לסוג התוכן ובדקו אותו ב-frontend לפני הצגת הווידג'ט.

#### הוספת השדה למודל התוכן

1. באפליקציית האינטרנט של Contentful, עברו ללשונית Content model ופתחו את סוג התוכן, למשל Blog Post.
2. לחצו על Add field ובחרו Boolean.
3. הזינו `Comments Enabled` כשם וודאו שמזהה השדה הוא `commentsEnabled`.
4. לחצו על Add and configure. באפשרותכם להגדיר ערך ברירת מחדל בלשונית Default value. Contentful מחיל ערכי ברירת מחדל על פריטים בעת יצירתם.
5. לחצו על Confirm, ולאחר מכן לחצו על Save כדי לשמור את סוג התוכן.

#### בדיקת השדה ב-Frontend

הגרסה הבאה של דף Next.js מציגה את הווידג'ט אלא אם השדה `commentsEnabled` של הפריט הוא `false`. פריטים שנוצרו לפני קיום השדה, ואין להם ערך עבורו, מציגים תגובות.

[inline-code-attrs-start title = 'app/blog/[slug]/page.js'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { FastComments } from 'fastcomments-nextjs';
import { getPostBySlug } from '@/lib/contentful';

export default async function BlogPostPage({ params }) {
    const { slug } = await params;
    const post = await getPostBySlug(slug);

    if (!post) {
        notFound();
    }

    const showComments = post.fields.commentsEnabled !== false;

    return (
        <article>
            <h1>{post.fields.title}</h1>
            {showComments && (
                <FastComments
                    key={post.sys.id}
                    tenantId="demo"
                    urlId={post.sys.id}
                />
            )}
        </article>
    );
}
[inline-code-end]

אם אתם מחוברים ל-FastComments, קטע הקוד למעלה מכיל את מזהה ה-tenant שלכם. אחרת, החליפו את `demo` במזהה ה-tenant שלכם.

כדי להציג תגובות רק בפריטים שבהם עורך הגדיר את השדה ל-`true`, השתמשו ב-`post.fields.commentsEnabled === true` במקום זאת.

הסתרת הווידג'ט אינה מוחקת את התגובות של הפריט. כאשר השדה מוחזר למצבו הקודם, שרשור התגובות הקיים מוצג שוב מכיוון שהוא עדיין מאוחסן תחת מזהה הפריט.

כדי לאפשר קריאת תגובות קיימות תוך מניעת תגובות חדשות, השאירו את הווידג'ט והעבירו `readonly={true}` לרכיב במקום להסתיר אותו. ראו [Prevent New Replies & Disable Votes](/guide-customizations-and-configuration.html#readonly).
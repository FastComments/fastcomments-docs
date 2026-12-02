שלב זה משתמש ב-Next.js App Router וב[ספריית FastComments Next.js](/guide-lib-nextjs.html), `fastcomments-nextjs`, שתומכת ב-Next.js 13 עד 16 עם React 18 או 19. התקינו את הספרייה ואת לקוח ה-Sanity בפרויקט ה-Next.js:

[inline-code-attrs-start title = 'התקנת החבילות'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs @sanity/client
[inline-code-end]

#### הצגת הווידג'ט בעמוד הפוסט

העמוד הוא Server Component. הוא שולח שאילתא לפוסט מ-Sanity לפי slug ומעביר את ה-`_id` של הפוסט לווידג'ט התגובות בתור `urlId`. צרו את `app/posts/[slug]/page.tsx`, תוך שימוש בלקוח משלב 1:

[inline-code-attrs-start title = 'app/posts/[slug]/page.tsx'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { FastComments } from 'fastcomments-nextjs';
import { client } from '../../../sanity/client';

const POST_QUERY = '*[_type == "post" && slug.current == $slug][0]{_id, title}';

export default async function PostPage({ params }: { params: Promise<{ slug: string }> }) {
    const { slug } = await params;
    const post = await client.fetch(POST_QUERY, { slug });
    if (!post) {
        notFound();
    }

    return (
        <article>
            <h1>{post.title}</h1>
            <FastComments
                key={post._id}
                tenantId="demo"
                urlId={post._id}
                url={`https://example.com/posts/${slug}`}
            />
        </article>
    );
}
[inline-code-end]

אם אתם מחוברים ל-FastComments, קטע הקוד למעלה מכיל את מזהה ה-tenant שלכם. אחרת, החליפו את `demo` במזהה ה-tenant שלכם.

הדוגמה מייבאת את הלקוח מ-`sanity/client.ts` בשורש הפרויקט. התאימו את נתיב הייבוא למיקום קובץ הלקוח שלכם. החליפו את `https://example.com/posts/` בכתובת ה-URL הציבורית של עמודי הפוסטים שלכם.

- `urlId` מזהה את שרשור התגובות. הוא מוגדר ל-`_id` של הפוסט.
- `url` הוא הקישור לעמוד ש-FastComments משתמש בו בהתראות.
- `key` גורם ל-React לטעון ווידג'ט חדש כאשר הקורא עובר מפוסט אחד למשנהו.
- הרכיב `FastComments` מצהיר על `'use client'` בעצמו, ולכן ניתן להציג אותו מ-Server Component ללא wrapper.

ב-Next.js 14 ומטה, `params` הוא אובייקט רגיל במקום Promise, ו-`await` עליו מחזיר את אותו אובייקט.

#### חשבונות EU

אם חשבון ה-FastComments שלכם נמצא באזור ה-EU, הוסיפו `region="eu"` לרכיב `FastComments`.
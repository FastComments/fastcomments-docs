דוגמה זו משתמשת ב-Next.js App Router וב-[ספריית FastComments ל-Next.js](/guide-lib-nextjs.html), `fastcomments-nextjs`, התומכת ב-Next.js 13 עד 16 עם React 18 או 19.

[inline-code-attrs-start title = 'התקנת ספריית FastComments ל-Next.js'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

העמוד שלהלן הוא רכיב שרת (server component) עבור הנתיב `/blog/[slug]`. הוא שולף את הרשומה באמצעות הפונקציה `getPostBySlug` מהשלב הקודם ומציג את ווידג'ט התגובות עם מזהה הרשומה בתור `urlId`:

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

    return (
        <article>
            <h1>{post.fields.title}</h1>
            <FastComments
                key={post.sys.id}
                tenantId="demo"
                urlId={post.sys.id}
            />
        </article>
    );
}
[inline-code-end]

אם אתם מחוברים ל-FastComments, קטע הקוד לעיל מכיל את מזהה ה-tenant שלכם. אחרת, החליפו את `demo` במזהה ה-tenant שלכם.

הערות על הדוגמה:

- הרכיב `FastComments` מצהיר בעצמו על `'use client'`, ולכן ניתן להציג אותו מרכיב שרת ללא wrapper.
- לקוח ה-Contentful פועל רק בשרת בעמוד זה, ולכן אסימון הגישה אינו נשלח לדפדפן ואין צורך בקידומת `NEXT_PUBLIC_` עבור משתני הסביבה.
- ה-prop‏ `key` גורם ל-React לטעון ווידג'ט חדש כאשר הקורא עובר מרשומה אחת לאחרת.
- `params` הוא promise ב-Next.js 15 ואילך. ב-Next.js 13 ו-14 הוא אובייקט פשוט, ו-`await` עליו מחזיר את אותו אובייקט.
- עבור חשבונות באזור ה-EU, הוסיפו `region="eu"` לרכיב.

ווידג'ט התגובות משתמש בכתובת ה-URL הנוכחית של העמוד כקישור במיילים של התראות ובעמוד הניהול. כדי לקשר תגובות לכתובת URL אחרת, העבירו prop‏ `url`. ראו [כיצד תגובות מקושרות לעמודים ולמאמרים](/guide-customizations-and-configuration.html#url-id).

עבור אפליקציות React שאינן משתמשות ב-Next.js, [ספריית ה-React](/guide-lib-react.html) מספקת את הרכיב `FastCommentsCommentWidget`, שמקבל את אותם props של `tenantId` ו-`urlId`.
שלב זה משתמש ב-Next.js App Router וב-[ספריית FastComments Next.js](/guide-lib-nextjs.html), `fastcomments-nextjs`, התומכת ב-Next.js 13 עד 16 עם React 18 או 19. התקינו את הספרייה בפרויקט ה-Next.js:

[inline-code-attrs-start title = 'התקנת ספריית FastComments Next.js'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

#### הצגת הווידג'ט בעמוד הכתבה

העמוד הוא Server Component. הוא מביא את הכתבה מ-Strapi לפי ה-slug ומעביר את ה-`documentId` של הכתבה לווידג'ט התגובות בתור `urlId`. צרו את `app/articles/[slug]/page.tsx`:

[inline-code-attrs-start title = 'app/articles/[slug]/page.tsx'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { FastComments } from 'fastcomments-nextjs';

async function getArticle(slug: string) {
    const res = await fetch(
        `${process.env.STRAPI_URL}/api/articles?filters[slug][$eq]=${encodeURIComponent(slug)}`,
        { headers: { Authorization: `Bearer ${process.env.STRAPI_API_TOKEN}` } }
    );
    if (!res.ok) {
        throw new Error(`Strapi request failed with status ${res.status}`);
    }
    const json = await res.json();
    return json.data[0];
}

export default async function ArticlePage({ params }: { params: Promise<{ slug: string }> }) {
    const { slug } = await params;
    const article = await getArticle(slug);
    if (!article) {
        notFound();
    }

    return (
        <article>
            <h1>{article.title}</h1>
            <FastComments
                key={article.documentId}
                tenantId="demo"
                urlId={article.documentId}
                url={`https://example.com/articles/${slug}`}
            />
        </article>
    );
}
[inline-code-end]

אם אתם מחוברים ל-FastComments, קטע הקוד למעלה מכיל את מזהה ה-tenant שלכם. אחרת, החליפו את `demo` במזהה ה-tenant שלכם.

הגדירו את `STRAPI_URL` ו-`STRAPI_API_TOKEN` בסביבת אפליקציית ה-Next.js, למשל ב-`.env.local`. אם לתפקיד ה-Public יש הרשאת `find`, אפשר להסיר את אפשרות ה-`headers`. החליפו את `https://example.com/articles/` בכתובת ה-URL הציבורית של עמודי הכתבות שלכם.

- `urlId` מזהה את שרשור התגובות. הוא מוגדר ל-`documentId` של הכתבה.
- `url` הוא הקישור לעמוד ש-FastComments משתמש בו בהתראות.
- `key` גורם ל-React לטעון ווידג'ט חדש כאשר הקורא עובר מכתבה אחת לאחרת.
- הרכיב `FastComments` מצהיר בעצמו על `'use client'`, ולכן ניתן להציג אותו מ-Server Component ללא wrapper.

ב-Next.js 14 ומטה, `params` הוא אובייקט רגיל ולא Promise, ו-`await` עליו מחזיר את אותו אובייקט.

#### חשבונות EU

אם חשבון ה-FastComments שלכם נמצא באזור ה-EU, הוסיפו `region="eu"` לרכיב `FastComments`.
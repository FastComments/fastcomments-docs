הדוגמה הזו משתמשת ב-Next.js App Router וב-[ספריית FastComments ל-Next.js](/guide-lib-nextjs.html), `fastcomments-nextjs`, שתומכת ב-Next.js 13 עד 16 עם React 18 או 19.

[inline-code-attrs-start title = 'התקנת ספריית FastComments ל-Next.js'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

העמוד למטה הוא רכיב שרת (server component) עבור הנתיב `/blog/[slug]`. הוא מניח שהפוסטים בבלוג הם סיפורים בתיקייה עם ה-slug `blog`, כך שה-slug המלא של פוסט הוא `blog/<slug>`. הוא מציג את תוכן הסיפור באמצעות `StoryblokBlock` ולאחר מכן את ווידג'ט התגובות, כאשר ה-UUID של הסיפור משמש כ-`urlId`:

[inline-code-attrs-start title = 'src/app/blog/[slug]/page.js'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { FastComments } from 'fastcomments-nextjs';
import { apiClient, StoryblokBlock } from '@/lib/storyblok';

export default async function BlogPostPage({ params }) {
    const { slug } = await params;
    const { data, error } = await apiClient.stories.get(`blog/${slug}`, {
        query: { version: 'published' },
    });

    if (error?.response.status === 404) {
        notFound();
    }
    if (error) {
        throw error;
    }

    const story = data.story;

    return (
        <>
            <StoryblokBlock block={story.content} />
            <FastComments
                key={story.uuid}
                tenantId="demo"
                urlId={story.uuid}
            />
        </>
    );
}
[inline-code-end]

אם אתם מחוברים ל-FastComments, קטע הקוד למעלה מכיל את מזהה ה-tenant שלכם. אחרת, החליפו את `demo` במזהה ה-tenant שלכם.

הערות על הדוגמה:

- הרכיב `FastComments` מצהיר בעצמו על `'use client'`, ולכן ניתן להציג אותו מרכיב שרת ללא wrapper.
- לקוח ה-API של Storyblok רץ רק בשרת בעמוד זה, ולכן אסימון הגישה אינו נשלח לדפדפן ואין צורך בקידומת `NEXT_PUBLIC_` עבור `STORYBLOK_DELIVERY_API_TOKEN`.
- ה-prop `key` גורם ל-React לטעון ווידג'ט חדש כאשר הקורא עובר מסיפור אחד למשנהו.
- `params` הוא promise ב-Next.js 15 ומעלה. ב-Next.js 13 ו-14 הוא אובייקט רגיל, ו-`await` עליו מחזיר את אותו אובייקט.
- עבור חשבונות באזור ה-EU, הוסיפו `region="eu"` לרכיב `FastComments`. הגדרה זו אינה תלויה באזור של ה-space של Storyblok.

ווידג'ט התגובות משתמש בכתובת ה-URL הנוכחית של העמוד כקישור במיילים של התראות ובעמוד הפיקוח. כדי לקשר תגובות ל-URL אחר, העבירו prop בשם `url`. ראו [כיצד תגובות קשורות לעמודים ולמאמרים](/guide-customizations-and-configuration.html#url-id).

עבור יישומי React שאינם משתמשים ב-Next.js, [ספריית React](/guide-lib-react.html) מספקת את הרכיב `FastCommentsCommentWidget`, שמקבל את אותם props של `tenantId` ו-`urlId`.

כדי לאפשר לעורכים לבחור באילו סיפורים יהיו תגובות והיכן הווידג'ט יופיע בסיפור, הציגו את הווידג'ט מתוך בלוק במקום זאת, כפי שמתואר ב-[הוספת בלוק FastComments לעורכים](#storyblok-fastcomments-block).
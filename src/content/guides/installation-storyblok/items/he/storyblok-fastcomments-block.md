במקום להציג את הווידג'ט בכל סטורי של ראוט, הפרונטאנד יכול להציג אותו מתוך בלוק. העורכים מוסיפים את הבלוק לסטוריז שאמורות לכלול תגובות, במיקום שבו התגובות אמורות להופיע. זה מחליף את הרכיב `FastComments` בעמוד מתוך [הוספת הווידג'ט ב-Next.js](#storyblok-nextjs).

#### יצירת הבלוק ב-Storyblok

1. במרחב העבודה (space) שלך ב-Storyblok, פתחו את ספריית הבלוקים (Block Library) ובחרו + New Block.
2. בחרו את סוג הבלוק Nestable.
3. הזינו `fastcomments` כשם הטכני. לבלוק אין צורך בשדות.

לאחר מכן, העורכים יכולים להוסיף את הבלוק לשדה הבלוקים של סטורי, כגון השדה `body` של סוג התוכן `page`, בעורך הוויזואלי. בתשובת ה-API, הבלוק מופיע בשדה עם `component: 'fastcomments'`.

#### הצגת הבלוק בפרונטאנד

רכיב בלוק מקבל את נתוני הבלוק, שאינם כוללים את ה-UUID של הסטורי. `StoryblokBlock` מעביר כל prop שאינו `block` לרכיב הרשום, ולכן העמוד מעביר את ה-UUID של הסטורי במורד השרשרת כ-prop בשם `storyUuid`.

צרו את הרכיב עבור הבלוק:

[inline-code-attrs-start title = 'src/components/FastCommentsBlock.jsx'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { FastComments } from 'fastcomments-nextjs';

export default function FastCommentsBlock({ storyUuid }) {
    if (!storyUuid) {
        return null;
    }

    return (
        <FastComments
            key={storyUuid}
            tenantId="demo"
            urlId={storyUuid}
        />
    );
}
[inline-code-end]

אם אתם מחוברים ל-FastComments, קטע הקוד למעלה מכיל את מזהה ה-tenant שלכם. אחרת, החליפו את `demo` במזהה ה-tenant שלכם.

רשמו אותו ב-`src/lib/storyblok.js`. המפתח חייב להתאים לשם הטכני של הבלוק:

[inline-code-attrs-start title = 'src/lib/storyblok.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createApiClient } from '@storyblok/api-client';
import { defineStoryblokBlocks } from '@storyblok/react';

import Page from '@/components/Page';
import FastCommentsBlock from '@/components/FastCommentsBlock';

export const apiClient = createApiClient({
    accessToken: process.env.STORYBLOK_DELIVERY_API_TOKEN,
    region: 'eu', // The region of your Storyblok space: eu, us, ap, ca, or cn.
});

export const { StoryblokBlock } = defineStoryblokBlocks(() => ({
    components: {
        page: Page,
        fastcomments: FastCommentsBlock,
    },
}));
[inline-code-end]

העבירו את `storyUuid` מהרכיב `page` לבלוקים בשדה ה-`body` שלו:

[inline-code-attrs-start title = 'src/components/Page.jsx'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { StoryblokBlock } from '@/lib/storyblok';

export default function Page({ block, storyUuid }) {
    return (
        <main>
            {block.body?.map((nestedBlock) => (
                <StoryblokBlock
                    block={nestedBlock}
                    key={nestedBlock._uid}
                    storyUuid={storyUuid}
                />
            ))}
        </main>
    );
}
[inline-code-end]

בראוט, העבירו את ה-UUID של הסטורי ל-`StoryblokBlock` ברמה העליונה, והסירו את הרכיב `FastComments` ואת הייבוא שלו:

[inline-code-attrs-start title = 'src/app/blog/[slug]/page.js'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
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

    return <StoryblokBlock block={data.story.content} storyUuid={data.story.uuid} />;
}
[inline-code-end]

הרכיב `page` במדריך של Storyblok ל-Next.js כבר מציג אלמנט `<main>`, ולכן הראוט מחזיר את `StoryblokBlock` ללא wrapper.

אם בלוק ה-FastComments ממוקם בתוך בלוק אחר, כגון grid, הרכיב של אותו בלוק חייב גם להעביר את `storyUuid` לאלמנטי ה-`StoryblokBlock` המקוננים שלו. אחרת, בלוק ה-FastComments לא יקבל UUID ולא יציג דבר.
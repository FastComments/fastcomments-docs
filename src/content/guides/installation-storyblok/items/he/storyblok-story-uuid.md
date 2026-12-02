ה-Content Delivery API מחזיר שני מזהים עבור כל סטורי:

- `uuid`: המזהה הייחודי של הסטורי במרחב העבודה (space), למשל `a3b5c7d9-1234-4f56-8a90-bcdef1234567`.
- `id`: מזהה הסטורי המספרי הישן (legacy). Storyblok ממשיך להחזיר אותו בתשובות ה-API עבור אינטגרציות קיימות, וממליץ להשתמש ב-`uuid` לפרויקטים חדשים.

השתמשו ב-`uuid` של הסטורי כ-`urlId` של FastComments. ה-`full_slug` של סטורי כולל את הנתיב של תיקיית האב שלו, ולכן הוא משתנה כאשר עורך משנה את ה-slug או מעביר את הסטורי לתיקייה אחרת. ה-`uuid` אינו תלוי ב-slug או בתיקייה, ולכן שרשור התגובות נשאר מחובר לסטורי גם כשה-URL שלו משתנה.

ההגדרה הנוכחית של Storyblok עבור Next.js משתמשת בחבילת `@storyblok/api-client` עבור ה-Content Delivery API וב-`@storyblok/react` לרינדור בלוקים:

[inline-code-attrs-start title = 'התקנת חבילות Storyblok'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install @storyblok/react @storyblok/api-client
[inline-code-end]

לקוח ה-API נוצר ב-`src/lib/storyblok.js`, כפי שמתואר במדריך של Storyblok ל-Next.js:

[inline-code-attrs-start title = 'src/lib/storyblok.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createApiClient } from '@storyblok/api-client';
import { defineStoryblokBlocks } from '@storyblok/react';

import Page from '@/components/Page';

export const apiClient = createApiClient({
    accessToken: process.env.STORYBLOK_DELIVERY_API_TOKEN,
    region: 'eu', // האזור של מרחב ה-Storyblok שלכם: eu, us, ap, ca, או cn.
});

export const { StoryblokBlock } = defineStoryblokBlocks(() => ({
    components: {
        page: Page,
    },
}));
[inline-code-end]

הפונקציה `apiClient.stories.get` מקבלת את ה-full slug של סטורי, מזהה מספרי או UUID, ומחזירה אובייקט עם המאפיינים `data` ו-`error`. הסטורי נמצא ב-`data.story`, וה-UUID שלו הוא `data.story.uuid`:

[inline-code-attrs-start title = 'קריאת ה-UUID של הסטורי'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const { data, error } = await apiClient.stories.get('blog/my-first-post', {
    query: { version: 'published' },
});
if (error) {
    throw error;
}

const storyUuid = data.story.uuid;
[inline-code-end]

הערך `version: 'published'` מחזיר את הגרסה המפורסמת של הסטורי. בקשה עם `version: 'draft'` דורשת טוקן גישה לתצוגה מקדימה (preview access token).

פרויקטים שמשתמשים בחבילה הישנה יותר `storyblok-js-client` מקבלים את אותו אובייקט סטורי מ-`storyblok.get('cdn/stories/blog/my-first-post', { version: 'published' })`, ב-`data.story`.
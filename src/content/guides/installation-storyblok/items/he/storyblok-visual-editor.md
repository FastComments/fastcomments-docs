עורך הוויזואל (Visual Editor) טוען את כתובת ה-URL של התצוגה המקדימה של ה-frontend, שהוגדרה תחת Settings > Visual Editor, בתוך iframe. Storyblok דורש שהתצוגה המקדימה תוגש דרך HTTPS. הווידג'ט של FastComments פועל באותו דף כמו באתר הציבורי, ולכן הוא כפוף לאותה בדיקת דומיין.

ישנן שתי דרכים לטפל בווידג'ט בעורך הוויזואל.

#### הצגת הווידג'ט בעורך הוויזואל

הוסיפו את הדומיין של כתובת ה-URL של התצוגה המקדימה ל[דף הגדרת הדומיינים](https://fastcomments.com/auth/my-account/configure-domains) של חשבון ה-FastComments שלכם. הווידג'ט בתצוגה המקדימה טוען את אותו שרשור כמו הדף הציבורי, מכיוון שה-`urlId` הוא ה-UUID של הסטורי בשני המקומות. תגובות שנשלחות מהתצוגה המקדימה הן תגובות אמיתיות באותו שרשור.

#### הסתרת הווידג'ט בעורך הוויזואל

עורך הוויזואל מוסיף פרמטרי שאילתה לכתובת ה-URL של התצוגה המקדימה, כולל `_storyblok`, שמכיל את המזהה המספרי של הסטורי הנערך. ה-frontend יכול לבדוק אם קיים פרמטר זה ולדלג על הווידג'ט. בנתיב מתוך [הוספת בלוק FastComments לעורכים](#storyblok-fastcomments-block), השמטת `storyUuid` גורמת לבלוק לא לרנדר דבר:

[inline-code-attrs-start title = 'src/app/blog/[slug]/page.js'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { apiClient, StoryblokBlock } from '@/lib/storyblok';

export default async function BlogPostPage({ params, searchParams }) {
    const { slug } = await params;
    const { _storyblok } = await searchParams;
    const inVisualEditor = _storyblok !== undefined;

    const { data, error } = await apiClient.stories.get(`blog/${slug}`, {
        query: { version: 'published' },
    });

    if (error?.response.status === 404) {
        notFound();
    }
    if (error) {
        throw error;
    }

    return (
        <StoryblokBlock
            block={data.story.content}
            storyUuid={inVisualEditor ? undefined : data.story.uuid}
        />
    );
}
[inline-code-end]

קריאת `searchParams` גורמת ל-Next.js לרנדר את הדף בזמן הבקשה במקום בזמן ה-build. אם התצוגה המקדימה פועלת כפריסה נפרדת, ניתן לבדוק במקום זאת משתנה סביבה שמוגדר רק באותה פריסה, מה ששומר על הדפים הציבוריים סטטיים.

הדוגמה הזו מציגה רק את טיפול התגובות. טעינת תוכן טיוטה ועדכונים חיים בעורך הוויזואל מכוסים ב[מדריך התצוגה המקדימה הוויזואלית של Storyblok ל-Next.js](https://www.storyblok.com/docs/quickstarts/nextjs/visual-preview).
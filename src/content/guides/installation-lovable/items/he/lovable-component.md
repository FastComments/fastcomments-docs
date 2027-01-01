פתחו את הטאב `Code` בסרגל הכלים של הפרויקט כדי לצפות בקבצי הפרויקט. ה-`dependencies` ב-`package.json` צריכים לכלול את `fastcomments-react` ואת `lodash`.

קובץ הקומפוננטה צריך להיות זהה לקוד הבא:

[inline-code-attrs-start title = 'src/components/Comments.tsx'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { lazy, Suspense, useEffect, useState } from 'react';

const CommentWidget = lazy(() =>
    import('fastcomments-react').then((module) => ({ default: module.FastCommentsCommentWidget }))
);

interface CommentsProps {
    urlId: string;
    url: string;
    pageTitle?: string;
}

export function Comments({ urlId, url, pageTitle }: CommentsProps) {
    const [isMounted, setIsMounted] = useState(false);

    useEffect(() => {
        setIsMounted(true);
    }, []);

    if (!isMounted) {
        return null;
    }

    return (
        <Suspense fallback={null}>
            <CommentWidget tenantId="demo" urlId={urlId} url={url} pageTitle={pageTitle} />
        </Suspense>
    );
}
[inline-code-end]

הערך `tenantId` חייב להיות מזהה הטננט שלכם. עם `demo`, הווידג\'ט טוען את חשבון הדמו הציבורי של FastComments.

אם חשבון ה-FastComments שלכם נמצא באזור ה-EU, הוסיפו `region="eu"` ל-`CommentWidget`.

#### רינדור בצד השרת

אפליקציות Lovable שנוצרו החל מה-13 במאי 2026 משתמשות ב-TanStack Start, שמרנדר דפים בשרת. בסביבות עבודה Enterprise, התאריך הוא ה-22 ביוני 2026. אפליקציות ישנות יותר משתמשות ב-React וב-Vite ומרנדרות דפים בדפדפן. כדי לראות באיזה סוג מדובר, פתחו את `package.json` בטאב `Code`. אפליקציות חדשות יותר מציינות את `@tanstack/react-start`.

הווידג\'ט של התגובות רץ בדפדפן. הקומפוננטה מייבאת את `fastcomments-react` רק לאחר ההרכבה (mount), כך שהחבילה אינה נטענת בזמן שהשרת מרנדר את הדף. אותה קומפוננטה עובדת בשני סוגי האפליקציות.

#### תיקון הקומפוננטה

אם הקומפוננטה שנוצרה שונה, למשל מכיוון שהיא מייבאת את `fastcomments-react` בראש הקובץ, הדביקו את הקוד לעיל בצ\'אט של הפרויקט ובקשו מ-Lovable להשתמש בו עבור `src/components/Comments.tsx`.

ניתן גם לערוך את הקובץ ישירות:

- בטאב `Code`, בתוכנית בתשלום. לחצו על הקובץ, בצעו את השינוי ולחצו על `Save`. בתוכנית ה-Free, עורך הקוד הוא לקריאה בלבד.
- במאגר GitHub מחובר. Lovable מסנכרן שינויים שנדחפו לבראנץ\' הפעיל בחזרה לפרויקט. חיבורים ל-github.com זמינים בכל התוכניות של Lovable.
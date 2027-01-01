Відкрийте вкладку `Code` на панелі інструментів проєкту, щоб переглянути файли проєкту. Залежності `dependencies` у `package.json` мають містити `fastcomments-react` та `lodash`.

Файл компонента має бути еквівалентним наведеному нижче коду:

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

Значення `tenantId` має бути вашим власним ідентифікатором орендаря. Зі значенням `demo` віджет завантажує публічний демо-акаунт FastComments.

Якщо ваш акаунт FastComments знаходиться в регіоні ЄС, додайте `region="eu"` до `CommentWidget`.

#### Серверний рендеринг

Застосунки Lovable, створені 13 травня 2026 року або пізніше, використовують TanStack Start, який рендерить сторінки на сервері. У робочих просторах Enterprise ця дата — 22 червня 2026 року. Старіші застосунки використовують React і Vite та рендерять сторінки в браузері. Щоб дізнатися, який варіант використовує проєкт, відкрийте `package.json` у вкладці `Code`. Новіші застосунки містять `@tanstack/react-start`.

Віджет коментарів працює в браузері. Компонент імпортує `fastcomments-react` після монтування, тому пакет не завантажується під час серверного рендерингу сторінки. Той самий компонент працює в обох типах застосунків.

#### Виправлення компонента

Якщо згенерований компонент відрізняється, наприклад, через імпорт `fastcomments-react` на початку файлу, вставте наведений вище код у чат проєкту та попросіть Lovable використати його для `src/components/Comments.tsx`.

Файл також можна редагувати безпосередньо:

- У вкладці `Code` на платному плані. Клацніть на файл, внесіть зміну та натисніть `Save`. На безкоштовному плані редактор коду доступний лише для читання.
- У підключеному репозиторії GitHub. Lovable синхронізує зміни, надіслані в активну гілку, назад у проєкт. Підключення до github.com доступні на всіх планах Lovable.
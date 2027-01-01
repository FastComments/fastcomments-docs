Откройте вкладку `Code` на панели инструментов проекта, чтобы просмотреть файлы проекта. В `dependencies` в `package.json` должны быть указаны `fastcomments-react` и `lodash`.

Файл компонента должен быть эквивалентен следующему коду:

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

Значение `tenantId` должно быть вашим собственным ID арендатора. С `demo` виджет загружает публичный демо-аккаунт FastComments.

Если ваш аккаунт FastComments находится в регионе ЕС, добавьте `region="eu"` к `CommentWidget`.

#### Серверный рендеринг

Приложения Lovable, созданные 13 мая 2026 года или позже, используют TanStack Start, который рендерит страницы на сервере. В рабочих пространствах Enterprise эта дата — 22 июня 2026 года. Более старые приложения используют React и Vite и рендерят страницы в браузере. Чтобы узнать, какой вариант использует проект, откройте `package.json` на вкладке `Code`. В более новых приложениях указан `@tanstack/react-start`.

Виджет комментариев работает в браузере. Компонент импортирует `fastcomments-react` после монтирования, поэтому пакет не загружается во время серверного рендеринга страницы. Один и тот же компонент работает в обоих типах приложений.

#### Исправление компонента

Если сгенерированный компонент отличается, например, потому что он импортирует `fastcomments-react` в начале файла, вставьте приведённый выше код в чат проекта и попросите Lovable использовать его для `src/components/Comments.tsx`.

Файл также можно отредактировать напрямую:

- На вкладке `Code` на платном тарифе. Кликните по файлу, внесите изменение и нажмите `Save`. На бесплатном тарифе редактор кода доступен только для чтения.
- В подключённом репозитории GitHub. Lovable синхронизирует изменения, отправленные в активную ветку, обратно в проект. Подключения к github.com доступны на всех тарифах Lovable.
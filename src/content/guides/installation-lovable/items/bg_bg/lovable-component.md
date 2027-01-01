Отворете таба `Code` в лентата с инструменти на проекта, за да видите файловете на проекта. В `dependencies` на `package.json` трябва да са изброени `fastcomments-react` и `lodash`.

Файлът с компонента трябва да е еквивалентен на следния код:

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

Стойността на `tenantId` трябва да е вашият собствен tenant ID. С `demo` уиджетът зарежда публичната демо сметка на FastComments.

Ако вашият FastComments акаунт е в EU региона, добавете `region="eu"` към `CommentWidget`.

#### Рендиране на сървъра

Lovable приложенията, създадени на или след 13 май 2026 г., използват TanStack Start, който рендерира страниците на сървъра. В Enterprise работни пространства датата е 22 юни 2026 г. По-старите приложения използват React и Vite и рендерират страниците в браузъра. За да видите кое използва даден проект, отворете `package.json` в таба `Code`. По-новите приложения изброяват `@tanstack/react-start`.

Уиджетът за коментари работи в браузъра. Компонентът импортира `fastcomments-react` след като е монтиран, така че пакетът не се зарежда, докато сървърът рендерира страницата. Същият компонент работи и в двата типа приложения.

#### Коригиране на компонента

Ако генерираният компонент е различен, например защото импортира `fastcomments-react` в началото на файла, поставете горния код в чата на проекта и помолете Lovable да го използва за `src/components/Comments.tsx`.

Файлът може да се редактира и директно:

- В таба `Code`, при платен план. Кликнете върху файла, направете промяната и кликнете `Save`. При Free плана редакторът на код е само за четене.
- В свързано GitHub хранилище. Lovable синхронизира промените, изпратени към активния клон, обратно в проекта. Връзки с github.com са налични във всички Lovable планове.
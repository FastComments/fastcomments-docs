Отворите `Code` таб у траци пројекта да бисте видели фајлове пројекта. `dependencies` у `package.json` треба да садржи `fastcomments-react` и `lodash`.

Фајл компоненте треба да буде еквивалентан следећем коду:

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

Вредност `tenantId` мора бити ваш сопствени ID тенанта. Са `demo`, виџет учитава јавни демо налог FastComments-а.

Ако је ваш FastComments налог у ЕУ региону, додајте `region="eu"` на `CommentWidget`.

#### Рендеровање на серверу

Lovable апликације направљене 13. маја 2026. или касније користе TanStack Start, који рендерује странице на серверу. У Enterprise радним просторима, датум је 22. јун 2026. Старије апликације користе React и Vite и рендерују странице у прегледачу. Да бисте видели који тип пројекат користи, отворите `package.json` у `Code` табу. Новије апликације наводе `@tanstack/react-start`.

Виџет за коментаре ради у прегледачу. Компонента импортује `fastcomments-react` тек након што се монтира, тако да пакет није учитан док сервер рендерује страницу. Иста компонента ради у оба типа апликација.

#### Исправка компоненте

Ако је генерисана компонента другачија, на пример зато што импортује `fastcomments-react` на врху фајла, налепите горњи код у чет пројекта и замолите Lovable да га користи за `src/components/Comments.tsx`.

Фајл се такође може директно уредити:

- У `Code` табу, на плаћеном плану. Кликните на фајл, направите измену и кликните `Save`. На Free плану, уређивач кода је само за читање.
- У повезаном GitHub репозиторијуму. Lovable синхронизује измене послате на активну грану назад у пројекат. Везе са github.com су доступне на свим Lovable плановима.
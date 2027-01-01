Otwórz zakładkę `Code` na pasku narzędzi projektu, aby wyświetlić pliki projektu. Sekcja `dependencies` w `package.json` powinna zawierać `fastcomments-react` oraz `lodash`.

Plik komponentu powinien być równoważny z poniższym kodem:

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

Wartość `tenantId` musi być Twoim własnym identyfikatorem tenant. Przy wartości `demo` widżet ładuje publiczne konto demonstracyjne FastComments.

Jeśli Twoje konto FastComments znajduje się w regionie UE, dodaj `region="eu"` do `CommentWidget`.

#### Renderowanie po stronie serwera

Aplikacje Lovable utworzone 13 maja 2026 roku lub później używają TanStack Start, który renderuje strony na serwerze. W przestrzeniach roboczych Enterprise datą graniczną jest 22 czerwca 2026 roku. Starsze aplikacje używają React i Vite oraz renderują strony w przeglądarce. Aby sprawdzić, którego rozwiązania używa projekt, otwórz `package.json` w zakładce `Code`. Nowsze aplikacje zawierają `@tanstack/react-start`.

Widżet komentarzy działa w przeglądarce. Komponent importuje `fastcomments-react` dopiero po zamontowaniu, więc pakiet nie jest ładowany podczas renderowania strony na serwerze. Ten sam komponent działa w obu typach aplikacji.

#### Poprawianie komponentu

Jeśli wygenerowany komponent jest inny, na przykład dlatego, że importuje `fastcomments-react` na początku pliku, wklej powyższy kod do czatu projektu i poproś Lovable o użycie go dla `src/components/Comments.tsx`.

Plik można również edytować bezpośrednio:

- W zakładce `Code`, na płatnym planie. Kliknij w plik, wprowadź zmianę i kliknij `Save`. W planie Free edytor kodu jest tylko do odczytu.
- W podłączonym repozytorium GitHub. Lovable synchronizuje zmiany wypchnięte do aktywnej gałęzi z powrotem do projektu. Połączenia z github.com są dostępne we wszystkich planach Lovable.
Åbn `Code`-fanen i projektets værktøjslinje for at se projektets filer. `dependencies` i `package.json` skal indeholde `fastcomments-react` og `lodash`.

Komponentfilen skal svare til følgende kode:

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

`tenantId`-værdien skal være din egen tenant-ID. Med `demo` indlæser widgetten den offentlige FastComments-demo-konto.

Hvis din FastComments-konto er i EU-regionen, skal du tilføje `region="eu"` til `CommentWidget`.

#### Server-rendering

Lovable-apps oprettet den 13. maj 2026 eller senere bruger TanStack Start, som renderer sider på serveren. I Enterprise-workspaces er datoen den 22. juni 2026. Ældre apps bruger React og Vite og renderer sider i browseren. For at se, hvilken type et projekt bruger, skal du åbne `package.json` i `Code`-fanen. Nyere apps angiver `@tanstack/react-start`.

Kommentar-widgetten kører i browseren. Komponenten importerer `fastcomments-react`, efter den er monteret, så pakken ikke indlæses, mens serveren renderer siden. Den samme komponent fungerer i begge typer apps.

#### Rettelse af komponenten

Hvis den genererede komponent er anderledes, f.eks. fordi den importerer `fastcomments-react` i toppen af filen, skal du indsætte koden ovenfor i projektchatten og bede Lovable om at bruge den til `src/components/Comments.tsx`.

Filen kan også redigeres direkte:

- I `Code`-fanen på en betalt plan. Klik ind i filen, foretag ændringen, og klik på `Save`. På Free-planen er kodeeditoren skrivebeskyttet.
- I et tilknyttet GitHub-repository. Lovable synkroniserer ændringer, der pushes til den aktive branch, tilbage til projektet. Forbindelser til github.com er tilgængelige på alle Lovable-planer.
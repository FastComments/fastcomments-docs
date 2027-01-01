Open het `Code` tabblad in de projectwerkbalk om de bestanden van het project te bekijken. De `dependencies` in `package.json` moeten `fastcomments-react` en `lodash` bevatten.

Het componentbestand moet gelijk zijn aan de volgende code:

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

De waarde van `tenantId` moet je eigen tenant-ID zijn. Met `demo` laadt de widget het openbare FastComments demo-account.

Als je FastComments-account in de EU-regio staat, voeg dan `region="eu"` toe aan `CommentWidget`.

#### Server Rendering

Lovable-apps die op of na 13 mei 2026 zijn aangemaakt, gebruiken TanStack Start, dat pagina's op de server rendert. In Enterprise-werkruimten is die datum 22 juni 2026. Oudere apps gebruiken React en Vite en renderen pagina's in de browser. Om te zien welke variant een project gebruikt, open je `package.json` in het `Code` tabblad. Nieuwere apps bevatten `@tanstack/react-start`.

De commentaarwidget draait in de browser. Het component importeert `fastcomments-react` pas nadat het is gemount, zodat het pakket niet wordt geladen terwijl de server de pagina rendert. Hetzelfde component werkt in beide soorten apps.

#### Het component corrigeren

Als het gegenereerde component anders is, bijvoorbeeld omdat het `fastcomments-react` bovenaan het bestand importeert, plak je de bovenstaande code in de projectchat en vraag je Lovable om het te gebruiken voor `src/components/Comments.tsx`.

Het bestand kan ook direct worden bewerkt:

- In het `Code` tabblad, op een betaald abonnement. Klik op het bestand, breng de wijziging aan en klik op `Save`. Op het Free-abonnement is de code-editor alleen-lezen.
- In een verbonden GitHub-repository. Lovable synchroniseert wijzigingen die naar de actieve branch zijn gepusht terug naar het project. Verbindingen met github.com zijn beschikbaar op alle Lovable-abonnementen.
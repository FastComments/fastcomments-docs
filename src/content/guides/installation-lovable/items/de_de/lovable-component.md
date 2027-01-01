Öffnen Sie den `Code`-Tab in der Projekt-Toolbar, um die Dateien des Projekts anzuzeigen. Die `dependencies` in `package.json` sollten `fastcomments-react` und `lodash` enthalten.

Die Komponentendatei sollte dem folgenden Code entsprechen:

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

Der Wert `tenantId` muss Ihre eigene Tenant-ID sein. Mit `demo` lädt das Widget das öffentliche FastComments-Demokonto.

Wenn sich Ihr FastComments-Konto in der EU-Region befindet, fügen Sie `region="eu"` zu `CommentWidget` hinzu.

#### Server-Rendering

Lovable-Apps, die am oder nach dem 13. Mai 2026 erstellt wurden, verwenden TanStack Start, das Seiten auf dem Server rendert. In Enterprise-Workspaces ist es der 22. Juni 2026. Ältere Apps verwenden React und Vite und rendern Seiten im Browser. Um zu sehen, welche Variante ein Projekt verwendet, öffnen Sie `package.json` im `Code`-Tab. Neuere Apps listen `@tanstack/react-start` auf.

Das Kommentar-Widget läuft im Browser. Die Komponente importiert `fastcomments-react` erst nach dem Mounten, sodass das Paket nicht geladen wird, während der Server die Seite rendert. Dieselbe Komponente funktioniert in beiden App-Typen.

#### Korrektur der Komponente

Wenn die generierte Komponente abweicht, zum Beispiel weil sie `fastcomments-react` am Anfang der Datei importiert, fügen Sie den obigen Code in den Projekt-Chat ein und bitten Sie Lovable, ihn für `src/components/Comments.tsx` zu verwenden.

Die Datei kann auch direkt bearbeitet werden:

- Im `Code`-Tab, mit einem kostenpflichtigen Plan. Klicken Sie in die Datei, nehmen Sie die Änderung vor und klicken Sie auf `Save`. Beim Free-Plan ist der Code-Editor schreibgeschützt.
- In einem verbundenen GitHub-Repository. Lovable synchronisiert Änderungen, die in den aktiven Branch gepusht wurden, zurück ins Projekt. Verbindungen zu github.com sind in allen Lovable-Plänen verfügbar.
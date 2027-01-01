Apri la scheda `Code` nella barra degli strumenti del progetto per visualizzare i file del progetto. Le `dependencies` in `package.json` dovrebbero elencare `fastcomments-react` e `lodash`.

Il file del componente dovrebbe essere equivalente al seguente codice:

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

Il valore `tenantId` deve essere il tuo ID tenant. Con `demo`, il widget carica l'account demo pubblico di FastComments.

Se il tuo account FastComments si trova nella regione UE, aggiungi `region="eu"` a `CommentWidget`.

#### Rendering lato server

Le app Lovable create a partire dal 13 maggio 2026 utilizzano TanStack Start, che esegue il rendering delle pagine sul server. Nei workspace Enterprise, la data è il 22 giugno 2026. Le app più vecchie utilizzano React e Vite ed eseguono il rendering delle pagine nel browser. Per vedere quale tipo utilizza un progetto, apri `package.json` nella scheda `Code`. Le app più recenti elencano `@tanstack/react-start`.

Il widget dei commenti viene eseguito nel browser. Il componente importa `fastcomments-react` dopo il montaggio, quindi il pacchetto non viene caricato mentre il server esegue il rendering della pagina. Lo stesso componente funziona in entrambi i tipi di app.

#### Correzione del componente

Se il componente generato è diverso, ad esempio perché importa `fastcomments-react` all'inizio del file, incolla il codice sopra nella chat del progetto e chiedi a Lovable di usarlo per `src/components/Comments.tsx`.

Il file può anche essere modificato direttamente:

- Nella scheda `Code`, con un piano a pagamento. Clicca sul file, apporta la modifica e clicca su `Save`. Con il piano Free, l'editor di codice è di sola lettura.
- In un repository GitHub collegato. Lovable sincronizza le modifiche inviate al branch attivo nel progetto. Le connessioni a github.com sono disponibili su tutti i piani di Lovable.
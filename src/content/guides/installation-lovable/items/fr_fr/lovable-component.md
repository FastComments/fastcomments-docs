Ouvrez l'onglet `Code` dans la barre d'outils du projet pour afficher les fichiers du projet. Les `dependencies` dans `package.json` doivent lister `fastcomments-react` et `lodash`.

Le fichier du composant doit être équivalent au code suivant :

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

La valeur `tenantId` doit être votre propre ID de tenant. Avec `demo`, le widget charge le compte de démonstration public de FastComments.

Si votre compte FastComments se trouve dans la région UE, ajoutez `region="eu"` à `CommentWidget`.

#### Rendu côté serveur

Les applications Lovable créées à partir du 13 mai 2026 utilisent TanStack Start, qui effectue le rendu des pages côté serveur. Dans les espaces de travail Enterprise, la date est le 22 juin 2026. Les applications plus anciennes utilisent React et Vite et effectuent le rendu des pages dans le navigateur. Pour savoir lequel un projet utilise, ouvrez `package.json` dans l'onglet `Code`. Les applications plus récentes listent `@tanstack/react-start`.

Le widget de commentaires s'exécute dans le navigateur. Le composant importe `fastcomments-react` après son montage, de sorte que le package n'est pas chargé pendant que le serveur effectue le rendu de la page. Le même composant fonctionne dans les deux types d'application.

#### Correction du composant

Si le composant généré est différent, par exemple parce qu'il importe `fastcomments-react` en haut du fichier, collez le code ci-dessus dans le chat du projet et demandez à Lovable de l'utiliser pour `src/components/Comments.tsx`.

Le fichier peut également être modifié directement :

- Dans l'onglet `Code`, avec un plan payant. Cliquez dans le fichier, effectuez la modification, puis cliquez sur `Save`. Avec le plan Free, l'éditeur de code est en lecture seule.
- Dans un dépôt GitHub connecté. Lovable synchronise les modifications poussées vers la branche active dans le projet. Les connexions à github.com sont disponibles sur tous les plans Lovable.
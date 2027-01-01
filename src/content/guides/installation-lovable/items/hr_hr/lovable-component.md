Otvorite karticu `Code` u alatnoj traci projekta kako biste pregledali datoteke projekta. `dependencies` u `package.json` trebaju sadržavati `fastcomments-react` i `lodash`.

Datoteka komponente trebala bi biti ekvivalentna sljedećem kodu:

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

Vrijednost `tenantId` mora biti vaš vlastiti ID najmoprimca (tenant ID). S `demo`, widget učitava javni demo račun FastComments.

Ako je vaš FastComments račun u EU regiji, dodajte `region="eu"` u `CommentWidget`.

#### Renderiranje na poslužitelju

Lovable aplikacije stvorene 13. svibnja 2026. ili kasnije koriste TanStack Start, koji renderira stranice na poslužitelju. U Enterprise radnim prostorima taj je datum 22. lipnja 2026. Starije aplikacije koriste React i Vite te renderiraju stranice u pregledniku. Da biste vidjeli koju vrstu projekt koristi, otvorite `package.json` u kartici `Code`. Novije aplikacije navode `@tanstack/react-start`.

Widget za komentare radi u pregledniku. Komponenta uvozi `fastcomments-react` nakon što se montira, tako da paket nije učitan dok poslužitelj renderira stranicu. Ista komponenta radi u obje vrste aplikacija.

#### Ispravljanje komponente

Ako je generirana komponenta drugačija, na primjer zato što uvozi `fastcomments-react` na vrhu datoteke, zalijepite gornji kod u chat projekta i zamolite Lovable da ga koristi za `src/components/Comments.tsx`.

Datoteku je moguće uređivati i izravno:

- U kartici `Code`, na plaćenom planu. Kliknite na datoteku, napravite promjenu i kliknite `Save`. Na besplatnom planu uređivač koda je samo za čitanje.
- U povezanom GitHub repozitoriju. Lovable sinkronizira promjene poslane na aktivnu granu natrag u projekt. Veze s github.com dostupne su na svim Lovable planovima.
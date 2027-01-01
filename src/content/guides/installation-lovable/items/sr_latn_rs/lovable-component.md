Otvorite tab `Code` u traci sa alatkama projekta da biste videli datoteke projekta. `dependencies` u `package.json` treba da sadrže `fastcomments-react` i `lodash`.

Fajl komponente treba da bude ekvivalentan sledećem kodu:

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

Vrednost `tenantId` mora biti vaš sopstveni tenant ID. Sa `demo`, vidžet učitava javni demo nalog FastComments.

Ako je vaš FastComments nalog u EU regionu, dodajte `region="eu"` u `CommentWidget`.

#### Renderovanje na serveru

Lovable aplikacije kreirane 13. maja 2026. ili kasnije koriste TanStack Start, koji renderuje stranice na serveru. U Enterprise radnim prostorima, datum je 22. jun 2026. Starije aplikacije koriste React i Vite i renderuju stranice u pregledaču. Da biste videli koji tip projekat koristi, otvorite `package.json` u tabu `Code`. Novije aplikacije navode `@tanstack/react-start`.

Vidžet za komentare radi u pregledaču. Komponenta uvozi `fastcomments-react` tek nakon što se montira, tako da paket nije učitan dok server renderuje stranicu. Isti komponenta radi u oba tipa aplikacija.

#### Ispravka komponente

Ako je generisana komponenta drugačija, na primer zato što uvozi `fastcomments-react` na vrhu fajla, nalepite gornji kod u chat projekta i zamolite Lovable da ga koristi za `src/components/Comments.tsx`.

Fajl se može uređivati i direktno:

- U tabu `Code`, na plaćenom planu. Kliknite na fajl, izvršite izmenu i kliknite na `Save`. Na Free planu, editor koda je samo za čitanje.
- U povezanom GitHub repozitorijumu. Lovable sinhronizuje izmene poslate na aktivnu granu nazad u projekat. Povezivanje sa github.com je dostupno na svim Lovable planovima.
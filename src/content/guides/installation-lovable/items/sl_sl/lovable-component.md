Odprite zavihek `Code` v orodni vrstici projekta, da si ogledate datoteke projekta. `dependencies` v `package.json` morajo vsebovati `fastcomments-react` in `lodash`.

Datoteka komponente mora biti enaka naslednji kodi:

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

Vrednost `tenantId` mora biti vaš lastni ID najemnika. Z `demo` se widget naloži iz javnega demo računa FastComments.

Če je vaš račun FastComments v regiji EU, dodajte `region="eu"` k `CommentWidget`.

#### Strežniško izrisovanje

Aplikacije Lovable, ustvarjene 13. maja 2026 ali kasneje, uporabljajo TanStack Start, ki izrisuje strani na strežniku. V Enterprise delovnih prostorih je ta datum 22. junij 2026. Starejše aplikacije uporabljajo React in Vite ter izrisujejo strani v brskalniku. Da ugotovite, kaj uporablja projekt, odprite `package.json` v zavihku `Code`. Novejše aplikacije navajajo `@tanstack/react-start`.

Widget za komentarje deluje v brskalniku. Komponenta uvozi `fastcomments-react` šele, ko je nameščena (mounted), tako da paket ni naložen med izrisovanjem strani na strežniku. Ista komponenta deluje v obeh vrstah aplikacij.

#### Popravljanje komponente

Če je ustvarjena komponenta drugačna, na primer zato, ker uvozi `fastcomments-react` na vrhu datoteke, prilepite zgornjo kodo v klepet projekta in prosite Lovable, da jo uporabi za `src/components/Comments.tsx`.

Datoteko je mogoče urejati tudi neposredno:

- V zavihku `Code`, pri plačljivem paketu. Kliknite v datoteko, naredite spremembo in kliknite `Save`. Pri brezplačnem paketu (Free) je urejevalnik kode samo za branje.
- V povezanem repozitoriju GitHub. Lovable sinhronizira spremembe, poslane na aktivno vejo, nazaj v projekt. Povezave na github.com so na voljo v vseh paketih Lovable.
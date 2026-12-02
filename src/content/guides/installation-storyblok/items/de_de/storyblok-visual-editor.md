Der Visual Editor lädt die Vorschau-URL des Frontends, die unter Settings > Visual Editor festgelegt ist, in einem iframe. Storyblok verlangt, dass die Vorschau über HTTPS bereitgestellt wird. Das FastComments-Widget läuft auf dieser Seite wie auf der öffentlichen Website und unterliegt daher derselben Domain-Prüfung.

Es gibt zwei Möglichkeiten, mit dem Widget im Visual Editor umzugehen.

#### Widget im Visual Editor anzeigen

Fügen Sie die Domain der Vorschau-URL zur [Domain-Konfigurationsseite](https://fastcomments.com/auth/my-account/configure-domains) Ihres FastComments-Kontos hinzu. Das Widget in der Vorschau lädt denselben Thread wie die öffentliche Seite, da die `urlId` an beiden Stellen die Story-UUID ist. Aus der Vorschau gepostete Kommentare sind echte Kommentare zu diesem Thread.

#### Widget im Visual Editor ausblenden

Der Visual Editor hängt Query-Parameter an die Vorschau-URL an, darunter `_storyblok`, das die numerische ID der bearbeiteten Story enthält. Das Frontend kann diesen Parameter prüfen und das Widget überspringen. In der Route aus [Add a FastComments Block for Editors](#storyblok-fastcomments-block) rendert der Block nichts, wenn `storyUuid` weggelassen wird:

[inline-code-attrs-start title = 'src/app/blog/[slug]/page.js'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { apiClient, StoryblokBlock } from '@/lib/storyblok';

export default async function BlogPostPage({ params, searchParams }) {
    const { slug } = await params;
    const { _storyblok } = await searchParams;
    const inVisualEditor = _storyblok !== undefined;

    const { data, error } = await apiClient.stories.get(`blog/${slug}`, {
        query: { version: 'published' },
    });

    if (error?.response.status === 404) {
        notFound();
    }
    if (error) {
        throw error;
    }

    return (
        <StoryblokBlock
            block={data.story.content}
            storyUuid={inVisualEditor ? undefined : data.story.uuid}
        />
    );
}
[inline-code-end]

Das Lesen von `searchParams` bewirkt, dass Next.js die Seite zur Anfragezeit statt zur Build-Zeit rendert. Wenn die Vorschau als separate Bereitstellung läuft, kann stattdessen eine Umgebungsvariable geprüft werden, die nur in dieser Bereitstellung gesetzt ist – so bleiben die öffentlichen Seiten statisch.

Dieses Beispiel zeigt nur die Kommentar-Verarbeitung. Das Laden von Entwurfsinhalten und Live-Updates im Visual Editor wird in [Storybloks Next.js Visual-Preview-Anleitung](https://www.storyblok.com/docs/quickstarts/nextjs/visual-preview) behandelt.
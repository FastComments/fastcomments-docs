Dieses Beispiel verwendet den Next.js App Router und die [FastComments Next.js-Bibliothek](/guide-lib-nextjs.html), `fastcomments-nextjs`, die Next.js 13 bis 16 mit React 18 oder 19 unterstützt.

[inline-code-attrs-start title = 'FastComments Next.js-Bibliothek installieren'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

Die folgende Seite ist eine Server-Komponente für die Route `/blog/[slug]`. Sie geht davon aus, dass die Blogbeiträge Stories in einem Ordner mit dem Slug `blog` sind, sodass der vollständige Slug eines Beitrags `blog/<slug>` lautet. Sie rendert den Story-Inhalt mit `StoryblokBlock` und anschließend das Kommentar-Widget mit der Story-UUID als `urlId`:

[inline-code-attrs-start title = 'src/app/blog/[slug]/page.js'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { FastComments } from 'fastcomments-nextjs';
import { apiClient, StoryblokBlock } from '@/lib/storyblok';

export default async function BlogPostPage({ params }) {
    const { slug } = await params;
    const { data, error } = await apiClient.stories.get(`blog/${slug}`, {
        query: { version: 'published' },
    });

    if (error?.response.status === 404) {
        notFound();
    }
    if (error) {
        throw error;
    }

    const story = data.story;

    return (
        <>
            <StoryblokBlock block={story.content} />
            <FastComments
                key={story.uuid}
                tenantId="demo"
                urlId={story.uuid}
            />
        </>
    );
}
[inline-code-end]

Wenn Sie bei FastComments angemeldet sind, enthält der obige Ausschnitt Ihre Tenant-ID. Ersetzen Sie andernfalls `demo` durch Ihre Tenant-ID.

Hinweise zum Beispiel:

- Die `FastComments`-Komponente deklariert selbst `'use client'`, sodass sie aus einer Server-Komponente ohne Wrapper gerendert werden kann.
- Der Storyblok-API-Client läuft auf dieser Seite nur auf dem Server, sodass das Access-Token nicht an den Browser gesendet wird und `STORYBLOK_DELIVERY_API_TOKEN` nicht das Präfix `NEXT_PUBLIC_` benötigt.
- Die `key`-Prop sorgt dafür, dass React ein neues Widget mountet, wenn der Leser von einer Story zu einer anderen navigiert.
- `params` ist ein Promise in Next.js 15 und höher. In Next.js 13 und 14 ist es ein einfaches Objekt, und `await` darauf gibt dasselbe Objekt zurück.
- Für Konten in der EU-Region fügen Sie der `FastComments`-Komponente `region="eu"` hinzu. Diese Einstellung ist unabhängig von der Region des Storyblok-Space.

Das Kommentar-Widget verwendet die aktuelle Seiten-URL als Link für Benachrichtigungs-E-Mails und die Moderationsseite. Um Kommentare mit einer anderen URL zu verknüpfen, übergeben Sie eine `url`-Prop. Siehe [Wie Kommentare mit Seiten und Artikeln verknüpft sind](/guide-customizations-and-configuration.html#url-id).

Für React-Anwendungen, die Next.js nicht verwenden, bietet die [React-Bibliothek](/guide-lib-react.html) die Komponente `FastCommentsCommentWidget`, die dieselben Props `tenantId` und `urlId` entgegennimmt.

Um Redakteuren die Auswahl zu ermöglichen, welche Stories Kommentare haben und wo das Widget in der Story erscheint, rendern Sie das Widget stattdessen über einen Block, wie in [FastComments-Block für Redakteure hinzufügen](#storyblok-fastcomments-block) beschrieben.
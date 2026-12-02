L'Editor Visivo carica l'URL di anteprima del frontend, impostato in Settings > Visual Editor, in un iframe. Storyblok richiede che l'anteprima sia servita tramite HTTPS. Il widget FastComments viene eseguito in quella pagina come sul sito pubblico, quindi è soggetto allo stesso controllo del dominio.

Ci sono due modi per gestire il widget nell'Editor Visivo.

#### Mostrare il Widget nell'Editor Visivo

Aggiungi il dominio dell'URL di anteprima alla [pagina di configurazione dei domini](https://fastcomments.com/auth/my-account/configure-domains) del tuo account FastComments. Il widget nell'anteprima carica lo stesso thread della pagina pubblica, perché l'`urlId` è l'UUID della storia in entrambi i casi. I commenti pubblicati dall'anteprima sono commenti reali su quel thread.

#### Nascondere il Widget nell'Editor Visivo

L'Editor Visivo aggiunge parametri di query all'URL di anteprima, incluso `_storyblok`, che contiene l'ID numerico della storia in fase di modifica. Il frontend può controllare questo parametro e saltare il widget. Nella route di [Aggiungere un Blocco FastComments per gli Editori](#storyblok-fastcomments-block), omettendo `storyUuid` il blocco non renderizza nulla:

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

La lettura di `searchParams` fa sì che Next.js renderizzi la pagina al momento della richiesta invece che al momento della build. Se l'anteprima viene eseguita come deployment separato, si può invece controllare una variabile d'ambiente impostata solo su quel deployment, mantenendo le pagine pubbliche statiche.

Questo esempio mostra solo la gestione dei commenti. Il caricamento del contenuto in bozza e degli aggiornamenti in tempo reale nell'Editor Visivo sono trattati nella [guida all'anteprima visiva Next.js di Storyblok](https://www.storyblok.com/docs/quickstarts/nextjs/visual-preview).
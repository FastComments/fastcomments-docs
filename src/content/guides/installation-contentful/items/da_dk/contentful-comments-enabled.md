For at lade redaktører slå kommentarer til eller fra for enkelte indlæg, skal du tilføje et Boolean-felt til indholdstypen og tjekke det i frontend, før widgetten renderes.

#### Tilføj feltet til indholdsmodellen

1. I Contentful-webappen skal du gå til fanen Content model og åbne indholdstypen, f.eks. Blog Post.
2. Klik på Add field og vælg Boolean.
3. Indtast `Comments Enabled` som navn, og tjek at felt-ID'et er `commentsEnabled`.
4. Klik på Add and configure. Du kan eventuelt angive en standardværdi under fanen Default value. Contentful anvender standardværdier på indlæg, når de oprettes.
5. Klik på Confirm, og klik derefter på Save for at gemme indholdstypen.

#### Tjek feltet i frontend

Følgende version af Next.js-siden renderer widgetten, medmindre indlæggets `commentsEnabled`-felt er `false`. Indlæg, der blev oprettet, før feltet eksisterede, og som ikke har en værdi for det, viser kommentarer.

[inline-code-attrs-start title = 'app/blog/[slug]/page.js'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { FastComments } from 'fastcomments-nextjs';
import { getPostBySlug } from '@/lib/contentful';

export default async function BlogPostPage({ params }) {
    const { slug } = await params;
    const post = await getPostBySlug(slug);

    if (!post) {
        notFound();
    }

    const showComments = post.fields.commentsEnabled !== false;

    return (
        <article>
            <h1>{post.fields.title}</h1>
            {showComments && (
                <FastComments
                    key={post.sys.id}
                    tenantId="demo"
                    urlId={post.sys.id}
                />
            )}
        </article>
    );
}
[inline-code-end]

Hvis du er logget ind på FastComments, indeholder kodestykket ovenfor dit tenant-ID. Ellers skal du erstatte `demo` med dit tenant-ID.

For kun at vise kommentarer på indlæg, hvor en redaktør har sat feltet til `true`, skal du i stedet bruge `post.fields.commentsEnabled === true`.

At skjule widgetten sletter ikke indlæggets kommentarer. Når feltet ændres tilbage, vises den eksisterende tråd igen, fordi den stadig er gemt under indlæggets ID.

For at tillade læsning af eksisterende kommentarer, mens nye forhindres, kan du beholde widgetten og i stedet sende `readonly={true}` til komponenten. Se [Forhind nye svar & deaktivér stemmer](/guide-customizations-and-configuration.html#readonly).
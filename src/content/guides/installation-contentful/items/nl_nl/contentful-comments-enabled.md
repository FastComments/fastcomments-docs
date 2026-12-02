Laat redacteuren reacties per afzonderlijke entry aan- of uitzetten door een Boolean-veld toe te voegen aan het content type en dit in de frontend te controleren vóór het renderen van de widget.

#### Voeg het Veld toe aan het Content Model

1. Ga in de Contentful web app naar het tabblad Content model en open het content type, bijvoorbeeld Blog Post.
2. Klik op Add field en selecteer Boolean.
3. Voer `Comments Enabled` in als naam en controleer of de veld-ID `commentsEnabled` is.
4. Klik op Add and configure. Stel optioneel een standaardwaarde in via het tabblad Default value. Contentful past standaardwaarden toe op entries wanneer ze worden aangemaakt.
5. Klik op Confirm en klik vervolgens op Save om het content type op te slaan.

#### Controleer het Veld in de Frontend

De volgende versie van de Next.js pagina rendert de widget, tenzij het veld `commentsEnabled` van de entry `false` is. Entries die zijn aangemaakt vóórdat het veld bestond, en er geen waarde voor hebben, tonen wél reacties.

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

Als je bent ingelogd bij FastComments, bevat het bovenstaande fragment je tenant-ID. Vervang anders `demo` door je tenant-ID.

Om reacties alleen te tonen op entries waar een redacteur het veld op `true` heeft gezet, gebruik je in plaats daarvan `post.fields.commentsEnabled === true`.

Het verbergen van de widget verwijdert de reacties van de entry niet. Wanneer het veld wordt teruggezet, wordt de bestaande thread opnieuw getoond, omdat deze nog steeds onder de entry-ID is opgeslagen.

Om bestaande reacties te kunnen lezen terwijl nieuwe worden voorkomen, behoud je de widget en geef je in plaats van het verbergen `readonly={true}` door aan de component. Zie [Nieuwe Reacties Voorkomen & Stemmen Uitschakelen](/guide-customizations-and-configuration.html#readonly).
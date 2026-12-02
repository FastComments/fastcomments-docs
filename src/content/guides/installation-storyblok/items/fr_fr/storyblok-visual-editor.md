L'éditeur visuel charge l'URL d'aperçu du frontend, définie sous Settings > Visual Editor, dans une iframe. Storyblok exige que l'aperçu soit servi en HTTPS. Le widget FastComments s'exécute dans cette page comme sur le site public, il est donc soumis à la même vérification de domaine.

Il existe deux façons de gérer le widget dans l'éditeur visuel.

#### Afficher le widget dans l'éditeur visuel

Ajoutez le domaine de l'URL d'aperçu à la [page de configuration des domaines](https://fastcomments.com/auth/my-account/configure-domains) de votre compte FastComments. Le widget dans l'aperçu charge le même fil de discussion que la page publique, car le `urlId` est l'UUID de l'histoire aux deux endroits. Les commentaires publiés depuis l'aperçu sont de vrais commentaires sur ce fil.

#### Masquer le widget dans l'éditeur visuel

L'éditeur visuel ajoute des paramètres de requête à l'URL d'aperçu, dont `_storyblok`, qui contient l'ID numérique de l'histoire en cours d'édition. Le frontend peut vérifier ce paramètre et ignorer le widget. Dans la route de [Ajouter un bloc FastComments pour les éditeurs](#storyblok-fastcomments-block), omettre `storyUuid` fait que le bloc ne rend rien :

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

La lecture de `searchParams` fait que Next.js rend la page au moment de la requête plutôt qu'au moment du build. Si l'aperçu s'exécute en tant que déploiement séparé, une variable d'environnement définie uniquement sur ce déploiement peut être vérifiée à la place, ce qui permet de garder les pages publiques statiques.

Cet exemple ne montre que la gestion des commentaires. Le chargement du contenu brouillon et les mises à jour en direct dans l'éditeur visuel sont couverts dans le [guide d'aperçu visuel Next.js de Storyblok](https://www.storyblok.com/docs/quickstarts/nextjs/visual-preview).
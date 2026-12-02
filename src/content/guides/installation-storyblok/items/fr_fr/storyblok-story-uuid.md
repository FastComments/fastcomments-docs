L'API Content Delivery renvoie deux identifiants pour chaque story :

- `uuid` : l'identifiant unique de la story dans l'espace, par exemple `a3b5c7d9-1234-4f56-8a90-bcdef1234567`.
- `id` : l'identifiant numérique historique de la story. Storyblok le conserve dans les réponses de l'API pour les intégrations existantes et recommande `uuid` pour les nouveaux projets.

Utilisez le `uuid` de la story comme `urlId` FastComments. Le `full_slug` d'une story inclut le chemin de son dossier parent, il change donc lorsqu'un éditeur modifie le slug ou déplace la story vers un autre dossier. Le `uuid` ne dépend ni du slug ni du dossier, ainsi le fil de commentaires reste attaché à la story lorsque son URL change.

La configuration Next.js actuelle de Storyblok utilise le paquet `@storyblok/api-client` pour l'API Content Delivery et `@storyblok/react` pour le rendu des blocs :

[inline-code-attrs-start title = 'Installer les paquets Storyblok'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install @storyblok/react @storyblok/api-client
[inline-code-end]

Le client API est créé dans `src/lib/storyblok.js`, comme dans le guide Next.js de Storyblok :

[inline-code-attrs-start title = 'src/lib/storyblok.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createApiClient } from '@storyblok/api-client';
import { defineStoryblokBlocks } from '@storyblok/react';

import Page from '@/components/Page';

export const apiClient = createApiClient({
    accessToken: process.env.STORYBLOK_DELIVERY_API_TOKEN,
    region: 'eu', // La région de votre espace Storyblok : eu, us, ap, ca ou cn.
});

export const { StoryblokBlock } = defineStoryblokBlocks(() => ({
    components: {
        page: Page,
    },
}));
[inline-code-end]

`apiClient.stories.get` prend le slug complet, l'identifiant numérique ou l'UUID d'une story, et renvoie un objet avec les propriétés `data` et `error`. La story se trouve dans `data.story`, et son UUID est `data.story.uuid` :

[inline-code-attrs-start title = 'Lire l\'UUID de la story'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const { data, error } = await apiClient.stories.get('blog/my-first-post', {
    query: { version: 'published' },
});
if (error) {
    throw error;
}

const storyUuid = data.story.uuid;
[inline-code-end]

`version: 'published'` renvoie la version publiée de la story. Demander `version: 'draft'` nécessite un jeton d'accès de prévisualisation.

Les projets qui utilisent l'ancien paquet `storyblok-js-client` obtiennent le même objet story via `storyblok.get('cdn/stories/blog/my-first-post', { version: 'published' })`, dans `data.story`.
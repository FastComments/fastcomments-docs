A Content Delivery API retorna dois identificadores para cada story:

- `uuid`: o identificador único do story no espaço, por exemplo `a3b5c7d9-1234-4f56-8a90-bcdef1234567`.
- `id`: o ID numérico legado do story. O Storyblok o mantém nas respostas da API para integrações existentes e recomenda o `uuid` para novos projetos.

Use o `uuid` do story como o `urlId` do FastComments. O `full_slug` de um story inclui o caminho da sua pasta pai, então ele muda quando um editor edita o slug ou move o story para outra pasta. O `uuid` não depende do slug ou da pasta, então o tópico de comentários permanece vinculado ao story quando sua URL muda.

A configuração atual do Storyblok para Next.js usa o pacote `@storyblok/api-client` para a Content Delivery API e o `@storyblok/react` para renderizar os blocos:

[inline-code-attrs-start title = 'Instale os Pacotes do Storyblok'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install @storyblok/react @storyblok/api-client
[inline-code-end]

O cliente da API é criado em `src/lib/storyblok.js`, como no guia do Storyblok para Next.js:

[inline-code-attrs-start title = 'src/lib/storyblok.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createApiClient } from '@storyblok/api-client';
import { defineStoryblokBlocks } from '@storyblok/react';

import Page from '@/components/Page';

export const apiClient = createApiClient({
    accessToken: process.env.STORYBLOK_DELIVERY_API_TOKEN,
    region: 'eu', // A região do seu espaço do Storyblok: eu, us, ap, ca ou cn.
});

export const { StoryblokBlock } = defineStoryblokBlocks(() => ({
    components: {
        page: Page,
    },
}));
[inline-code-end]

O `apiClient.stories.get` recebe o full slug, o ID numérico ou o UUID de um story e retorna um objeto com as propriedades `data` e `error`. O story está em `data.story`, e seu UUID é `data.story.uuid`:

[inline-code-attrs-start title = 'Leia o UUID do Story'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const { data, error } = await apiClient.stories.get('blog/my-first-post', {
    query: { version: 'published' },
});
if (error) {
    throw error;
}

const storyUuid = data.story.uuid;
[inline-code-end]

O `version: 'published'` retorna a versão publicada do story. Solicitar `version: 'draft'` requer um token de acesso de preview.

Projetos que usam o pacote mais antigo `storyblok-js-client` obtêm o mesmo objeto de story a partir de `storyblok.get('cdn/stories/blog/my-first-post', { version: 'published' })`, em `data.story`.
Em vez de renderizar o widget em todas as stories de uma rota, o frontend pode renderizá-lo a partir de um bloco. Os editores adicionam o bloco às stories que devem ter comentários, na posição onde os comentários devem aparecer. Isso substitui o componente `FastComments` na página de [Adicionar o Widget no Next.js](#storyblok-nextjs).

#### Criar o Bloco no Storyblok

1. No seu espaço do Storyblok, abra a Block Library e selecione + New Block.
2. Escolha o tipo de bloco Nestable.
3. Insira `fastcomments` como o nome técnico. O bloco não precisa de campos.

Os editores podem então adicionar o bloco ao campo de blocos de uma story, como o campo `body` do tipo de conteúdo `page`, no Visual Editor. Na resposta da API, o bloco aparece no campo com `component: 'fastcomments'`.

#### Renderizar o Bloco no Frontend

Um componente de bloco recebe os dados do bloco, que não incluem o UUID da story. `StoryblokBlock` passa quaisquer props diferentes de `block` para o componente registrado, então a página passa o UUID da story para baixo como uma prop `storyUuid`.

Crie o componente para o bloco:

[inline-code-attrs-start title = 'src/components/FastCommentsBlock.jsx'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { FastComments } from 'fastcomments-nextjs';

export default function FastCommentsBlock({ storyUuid }) {
    if (!storyUuid) {
        return null;
    }

    return (
        <FastComments
            key={storyUuid}
            tenantId="demo"
            urlId={storyUuid}
        />
    );
}
[inline-code-end]

Se você estiver logado no FastComments, o trecho acima contém seu tenant ID. Caso contrário, substitua `demo` pelo seu tenant ID.

Registre-o em `src/lib/storyblok.js`. A chave deve corresponder ao nome técnico do bloco:

[inline-code-attrs-start title = 'src/lib/storyblok.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createApiClient } from '@storyblok/api-client';
import { defineStoryblokBlocks } from '@storyblok/react';

import Page from '@/components/Page';
import FastCommentsBlock from '@/components/FastCommentsBlock';

export const apiClient = createApiClient({
    accessToken: process.env.STORYBLOK_DELIVERY_API_TOKEN,
    region: 'eu', // A região do seu espaço Storyblok: eu, us, ap, ca ou cn.
});

export const { StoryblokBlock } = defineStoryblokBlocks(() => ({
    components: {
        page: Page,
        fastcomments: FastCommentsBlock,
    },
}));
[inline-code-end]

Passe `storyUuid` do componente `page` para os blocos em seu campo `body`:

[inline-code-attrs-start title = 'src/components/Page.jsx'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { StoryblokBlock } from '@/lib/storyblok';

export default function Page({ block, storyUuid }) {
    return (
        <main>
            {block.body?.map((nestedBlock) => (
                <StoryblokBlock
                    block={nestedBlock}
                    key={nestedBlock._uid}
                    storyUuid={storyUuid}
                />
            ))}
        </main>
    );
}
[inline-code-end]

Na rota, passe o UUID da story para o `StoryblokBlock` de nível superior e remova o componente `FastComments` e seu import:

[inline-code-attrs-start title = 'src/app/blog/[slug]/page.js'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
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

    return <StoryblokBlock block={data.story.content} storyUuid={data.story.uuid} />;
}
[inline-code-end]

O componente `page` no guia do Next.js do Storyblok já renderiza um elemento `<main>`, então a rota retorna `StoryblokBlock` sem um wrapper.

Se o bloco FastComments for colocado dentro de outro bloco, como um grid, o componente desse bloco também deve passar `storyUuid` para seus elementos `StoryblokBlock` aninhados. Caso contrário, o bloco FastComments não receberá nenhum UUID e não renderizará nada.
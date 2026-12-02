Bir rotanın her hikâyesinde widget'ı render etmek yerine, frontend onu bir bloktan render edebilir. Editörler, yorumların görünmesini istedikleri hikâyelere bloğu, yorumların görünmesi gereken konuma ekler. Bu, [Widget'ı Next.js'e Ekleme](#storyblok-nextjs) bölümündeki sayfadaki `FastComments` bileşeninin yerini alır.

#### Bloğu Storyblok'ta Oluşturma

1. Storyblok alanınızda (space), Block Library'ı açın ve + New Block seçeneğini seçin.
2. Nestable blok türünü seçin.
3. Teknik ad olarak `fastcomments` girin. Bloğun alanlara ihtiyacı yoktur.

Editörler daha sonra bloğu, Visual Editor'da bir hikâyenin blok alanına, örneğin `page` içerik türünün `body` alanına ekleyebilir. API yanıtında blok, alanda `component: 'fastcomments'` olarak görünür.

#### Bloğu Frontend'de Render Etme

Bir blok bileşeni, hikâye UUID'sini içermeyen blok verisini alır. `StoryblokBlock`, `block` dışındaki tüm prop'ları kayıtlı bileşene iletir, bu nedenle sayfa hikâye UUID'sini bir `storyUuid` prop'u olarak aşağı aktarır.

Bloğun bileşenini oluşturun:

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

FastComments'a giriş yaptıysanız, yukarıdaki snippet sizin tenant ID'nizi içerir. Aksi takdirde, `demo` yerine kendi tenant ID'nizi yazın.

Bunu `src/lib/storyblok.js` içinde kaydedin. Anahtar, bloğun teknik adıyla eşleşmelidir:

[inline-code-attrs-start title = 'src/lib/storyblok.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createApiClient } from '@storyblok/api-client';
import { defineStoryblokBlocks } from '@storyblok/react';

import Page from '@/components/Page';
import FastCommentsBlock from '@/components/FastCommentsBlock';

export const apiClient = createApiClient({
    accessToken: process.env.STORYBLOK_DELIVERY_API_TOKEN,
    region: 'eu', // Storyblok alanınızın bölgesi: eu, us, ap, ca veya cn.
});

export const { StoryblokBlock } = defineStoryblokBlocks(() => ({
    components: {
        page: Page,
        fastcomments: FastCommentsBlock,
    },
}));
[inline-code-end]

`page` bileşeninden `body` alanındaki bloklara `storyUuid` değerini iletin:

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

Rotada, hikâye UUID'sini en üst düzey `StoryblokBlock` bileşenine iletin ve `FastComments` bileşenini ile import ifadesini kaldırın:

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

Storyblok'un Next.js rehberindeki `page` bileşeni zaten bir `<main>` öğesi render ettiği için, rota `StoryblokBlock` bileşenini sarmalayıcı olmadan döndürür.

FastComments bloğu, bir grid gibi başka bir bloğun içine yerleştirilmişse, o bloğun bileşeni de `storyUuid` değerini kendi iç içe `StoryblokBlock` öğelerine iletmelidir. Aksi takdirde FastComments bloğu hiçbir UUID almaz ve hiçbir şey render etmez.
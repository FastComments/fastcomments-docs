Bu örnek, Next.js App Router'ı ve Next.js 13 ile 16 sürümlerini React 18 veya 19 ile destekleyen [FastComments Next.js kütüphanesini](/guide-lib-nextjs.html), `fastcomments-nextjs`, kullanır.

[inline-code-attrs-start title = 'FastComments Next.js Kütüphanesini Yükleyin'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

Aşağıdaki sayfa, `/blog/[slug]` rotası için bir sunucu bileşenidir. Blog yazılarının slug'ı `blog` olan bir klasördeki hikayeler olduğunu varsayar, yani bir yazının tam slug'ı `blog/<slug>` şeklindedir. Hikaye içeriğini `StoryblokBlock` ile, ardından yorum bileşenini hikaye UUID'si `urlId` olarak kullanarak render eder:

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

FastComments'a giriş yaptıysanız, yukarıdaki kod parçası sizin kiracı (tenant) kimliğinizi içerir. Aksi takdirde, `demo` yerine kendi kiracı kimliğinizi yazın.

Örnek hakkında notlar:

- `FastComments` bileşeni kendi içinde `'use client'` bildirir, bu nedenle bir sarmalayıcı olmadan sunucu bileşeninden render edilebilir.
- Storyblok API istemcisi bu sayfada yalnızca sunucuda çalışır, böylece erişim token'ı tarayıcıya gönderilmez ve `STORYBLOK_DELIVERY_API_TOKEN`'ın `NEXT_PUBLIC_` önekine ihtiyacı olmaz.
- `key` prop'u, okuyucu bir hikayeden diğerine geçtiğinde React'in yeni bir widget oluşturmasını sağlar.
- `params`, Next.js 15 ve sonrasında bir promise'dir. Next.js 13 ve 14'te düz bir nesnedir ve üzerinde `await` kullanmak aynı nesneyi döndürür.
- AB bölgesindeki hesaplar için `FastComments` bileşenine `region="eu"` ekleyin. Bu ayar, Storyblok alanının (space) bölgesinden bağımsızdır.

Yorum bileşeni, bildirim e-postaları ve moderasyon sayfası için bağlantı olarak geçerli sayfa URL'sini kullanır. Yorumları farklı bir URL'ye bağlamak için bir `url` prop'u iletin. Bkz. [Yorumların Sayfalara ve Makalelere Nasıl Bağlandığı](/guide-customizations-and-configuration.html#url-id).

Next.js kullanmayan React uygulamaları için, [React kütüphanesi](/guide-lib-react.html), aynı `tenantId` ve `urlId` prop'larını alan `FastCommentsCommentWidget` bileşenini sağlar.

Editörlerin hangi hikayelerin yorum alacağını ve widget'ın hikayede nerede görüneceğini seçebilmesi için, widget'ı bir blok üzerinden render edin; ayrıntılar için bkz. [Editörler için FastComments Bloğu Ekleme](#storyblok-fastcomments-block).
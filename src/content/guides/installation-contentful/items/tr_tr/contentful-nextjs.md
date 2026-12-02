Bu örnek, Next.js App Router ve Next.js 13 ile 16 sürümlerini React 18 veya 19 ile destekleyen [FastComments Next.js kütüphanesini](/guide-lib-nextjs.html), `fastcomments-nextjs`, kullanır.

[inline-code-attrs-start title = 'FastComments Next.js Kütüphanesini Yükleyin'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

Aşağıdaki sayfa, `/blog/[slug]` rotası için bir sunucu bileşenidir. Önceki adımdaki `getPostBySlug` fonksiyonu ile girdiyi çeker ve yorum bileşenini girdi kimliğini `urlId` olarak kullanarak render eder:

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

    return (
        <article>
            <h1>{post.fields.title}</h1>
            <FastComments
                key={post.sys.id}
                tenantId="demo"
                urlId={post.sys.id}
            />
        </article>
    );
}
[inline-code-end]

FastComments'e giriş yaptıysanız, yukarıdaki kod parçası kiracı kimliğinizi (tenant ID) içerir. Aksi takdirde, `demo` yerine kendi kiracı kimliğinizi yazın.

Örnek hakkında notlar:

- `FastComments` bileşeni `'use client'` tanımını kendi içinde bildirir, bu nedenle bir sarmalayıcı olmadan sunucu bileşeninden render edilebilir.
- Contentful istemcisi bu sayfada yalnızca sunucuda çalışır, böylece erişim anahtarı tarayıcıya gönderilmez ve ortam değişkenlerinin `NEXT_PUBLIC_` önekine ihtiyacı olmaz.
- `key` prop'u, okuyucu bir girdiden diğerine geçtiğinde React'in yeni bir bileşen oluşturmasını sağlar.
- `params`, Next.js 15 ve sonrasında bir promise'tır. Next.js 13 ve 14'te düz bir nesnedir ve üzerinde `await` kullanmak aynı nesneyi döndürür.
- EU bölgesindeki hesaplar için bileşene `region="eu"` ekleyin.

Yorum bileşeni, bildirim e-postaları ve moderasyon sayfası için bağlantı olarak geçerli sayfa URL'sini kullanır. Yorumları farklı bir URL'ye bağlamak için bir `url` prop'u iletin. Bkz. [Yorumlar Sayfalar ve Makalelerle Nasıl İlişkilendirilir](/guide-customizations-and-configuration.html#url-id).

Next.js kullanmayan React uygulamaları için, [React kütüphanesi](/guide-lib-react.html), aynı `tenantId` ve `urlId` prop'larını alan `FastCommentsCommentWidget` bileşenini sağlar.
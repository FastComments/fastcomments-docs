Bu adım, Next.js 13 ile 16 sürümlerini React 18 veya 19 ile destekleyen Next.js App Router'ı ve [FastComments Next.js kütüphanesini](/guide-lib-nextjs.html), `fastcomments-nextjs` kullanır. Kütüphaneyi ve Sanity client'ını Next.js projesine yükleyin:

[inline-code-attrs-start title = 'Paketleri Yükleyin'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs @sanity/client
[inline-code-end]

#### Widget'ı Yazı Sayfasında Gösterme

Sayfa bir Server Component'tir. Sanity'den yazıyı slug'a göre sorgular ve yazının `_id` değerini yorum widget'ına `urlId` olarak iletir. `app/posts/[slug]/page.tsx` dosyasını oluşturun ve Adım 1'deki client'ı kullanın:

[inline-code-attrs-start title = 'app/posts/[slug]/page.tsx'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { FastComments } from 'fastcomments-nextjs';
import { client } from '../../../sanity/client';

const POST_QUERY = '*[_type == "post" && slug.current == $slug][0]{_id, title}';

export default async function PostPage({ params }: { params: Promise<{ slug: string }> }) {
    const { slug } = await params;
    const post = await client.fetch(POST_QUERY, { slug });
    if (!post) {
        notFound();
    }

    return (
        <article>
            <h1>{post.title}</h1>
            <FastComments
                key={post._id}
                tenantId="demo"
                urlId={post._id}
                url={`https://example.com/posts/${slug}`}
            />
        </article>
    );
}
[inline-code-end]

FastComments'e giriş yaptıysanız, yukarıdaki kod parçacığı tenant ID'nizi içerir. Aksi takdirde, `demo` yerine kendi tenant ID'nizi yazın.

Örnek, client'ı proje kökündeki `sanity/client.ts` dosyasından içe aktarır. İçe aktarma yolunu kendi client dosyanızın konumuna göre ayarlayın. `https://example.com/posts/` kısmını yazı sayfalarınızın herkese açık URL'si ile değiştirin.

- `urlId` yorum dizisini tanımlar. Yazının `_id` değerine ayarlanır.
- `url`, FastComments'un bildirimlerde kullandığı sayfanın bağlantısıdır.
- `key`, okuyucu bir yazıdan diğerine geçtiğinde React'in yeni bir widget oluşturmasını sağlar.
- `FastComments` bileşeni kendisi `'use client'` bildirir, bu nedenle bir sarmalayıcı olmadan bir Server Component'ten gösterilebilir.

Next.js 14 ve öncesinde `params`, bir Promise yerine düz bir nesnedir ve üzerinde `await` kullanmak aynı nesneyi döndürür.

#### AB Hesapları

FastComments hesabınız AB bölgesindeyse, `FastComments` bileşenine `region="eu"` ekleyin.
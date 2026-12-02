Bu adım, Next.js 13 ile 16 sürümlerini React 18 veya 19 ile destekleyen Next.js App Router'ı ve [FastComments Next.js kütüphanesini](/guide-lib-nextjs.html) (`fastcomments-nextjs`) kullanır. Kütüphaneyi Next.js projesine yükleyin:

[inline-code-attrs-start title = 'FastComments Next.js Kütüphanesini Yükleyin'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

#### Widget'ı Yazı Sayfasında Gösterin

Sayfa bir Server Component'tir. Yazıyı Strapi'den slug ile çeker ve yazının `documentId` değerini yorum widget'ına `urlId` olarak iletir. `app/articles/[slug]/page.tsx` dosyasını oluşturun:

[inline-code-attrs-start title = 'app/articles/[slug]/page.tsx'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { FastComments } from 'fastcomments-nextjs';

async function getArticle(slug: string) {
    const res = await fetch(
        `${process.env.STRAPI_URL}/api/articles?filters[slug][$eq]=${encodeURIComponent(slug)}`,
        { headers: { Authorization: `Bearer ${process.env.STRAPI_API_TOKEN}` } }
    );
    if (!res.ok) {
        throw new Error(`Strapi request failed with status ${res.status}`);
    }
    const json = await res.json();
    return json.data[0];
}

export default async function ArticlePage({ params }: { params: Promise<{ slug: string }> }) {
    const { slug } = await params;
    const article = await getArticle(slug);
    if (!article) {
        notFound();
    }

    return (
        <article>
            <h1>{article.title}</h1>
            <FastComments
                key={article.documentId}
                tenantId="demo"
                urlId={article.documentId}
                url={`https://example.com/articles/${slug}`}
            />
        </article>
    );
}
[inline-code-end]

FastComments'e giriş yaptıysanız, yukarıdaki kod parçacığı kiracı (tenant) kimliğinizi içerir. Aksi halde `demo` yerine kendi kiracı kimliğinizi yazın.

`STRAPI_URL` ve `STRAPI_API_TOKEN` değerlerini Next.js uygulamasının ortamında, örneğin `.env.local` dosyasında ayarlayın. Public rolünün `find` izni varsa `headers` seçeneğini kaldırın. `https://example.com/articles/` yerine yazı sayfalarınızın herkese açık URL'sini yazın.

- `urlId` yorum dizisini tanımlar. Yazının `documentId` değerine ayarlanır.
- `url`, FastComments'un bildirimlerde kullandığı sayfa bağlantısıdır.
- `key`, okuyucu bir yazıdan diğerine geçtiğinde React'in yeni bir widget oluşturmasını sağlar.
- `FastComments` bileşeni kendisi `'use client'` bildirimi yaptığı için, bir sarmalayıcı olmadan Server Component'ten gösterilebilir.

Next.js 14 ve önceki sürümlerde `params` bir Promise yerine düz bir nesnedir ve üzerinde `await` kullanmak aynı nesneyi döndürür.

#### AB Hesapları

FastComments hesabınız AB bölgesindeyse, `FastComments` bileşenine `region="eu"` ekleyin.
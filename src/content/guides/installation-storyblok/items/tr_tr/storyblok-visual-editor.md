Görsel Düzenleyici, Settings > Visual Editor altında ayarlanan önizleme URL'sini bir iframe içinde yükler. Storyblok, önizlemenin HTTPS üzerinden sunulmasını gerektirir. FastComments widget'ı o sayfada, herkese açık sitedeki gibi çalışır, bu nedenle aynı alan adı kontrolüne tabidir.

Widget'ı Görsel Düzenleyici'de ele almanın iki yolu vardır.

#### Widget'ı Görsel Düzenleyici'de Gösterme

Önizleme URL'sinin alan adını FastComments hesabınızın [alan adı yapılandırma sayfasına](https://fastcomments.com/auth/my-account/configure-domains) ekleyin. Önizlemedeki widget, herkese açık sayfayla aynı konuyu yükler, çünkü `urlId` her iki yerde de story UUID'sidir. Önizlemeden gönderilen yorumlar, o konudaki gerçek yorumlardır.

#### Widget'ı Görsel Düzenleyici'de Gizleme

Görsel Düzenleyici, önizleme URL'sine `_storyblok` dahil olmak üzere sorgu parametreleri ekler; bu parametre, düzenlenen story'nin sayısal kimliğini içerir. Frontend bu parametreyi kontrol edebilir ve widget'ı atlayabilir. [Editörler için FastComments Bloğu Ekleme](#storyblok-fastcomments-block) bölümündeki rotada, `storyUuid` değerini çıkarırsanız blok hiçbir şey oluşturmaz:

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

`searchParams` değerini okumak, Next.js'in sayfayı derleme zamanı yerine istek zamanında oluşturmasını sağlar. Önizleme ayrı bir dağıtım olarak çalışıyorsa, bunun yerine yalnızca o dağıtımda ayarlanan bir ortam değişkeni kontrol edilebilir; bu, herkese açık sayfaları statik tutar.

Bu örnek yalnızca yorum işlemeyi gösterir. Görsel Düzenleyici'de taslak içeriğin yüklenmesi ve canlı güncellemeler [Storyblok'un Next.js görsel önizleme kılavuzunda](https://www.storyblok.com/docs/quickstarts/nextjs/visual-preview) ele alınmaktadır.
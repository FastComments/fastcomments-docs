Content Delivery API her hikâye için iki tanımlayıcı döndürür:

- `uuid`: alandaki (space) hikâyenin benzersiz tanımlayıcısı, örneğin `a3b5c7d9-1234-4f56-8a90-bcdef1234567`.
- `id`: eski (legacy) sayısal hikâye kimliği. Storyblok, mevcut entegrasyonlar için bunu API yanıtlarında tutmaya devam ediyor ve yeni projeler için `uuid` kullanılmasını öneriyor.

FastComments `urlId` olarak hikâyenin `uuid` değerini kullanın. Bir hikâyenin `full_slug` değeri üst klasörünün yolunu içerir, bu nedenle bir editör slug'ı düzenlediğinde veya hikâyeyi başka bir klasöre taşıdığında değişir. `uuid` ise slug'a veya klasöre bağlı değildir, böylece URL değiştiğinde yorum dizisi hikâyeye bağlı kalır.

Storyblok'un güncel Next.js kurulumu, Content Delivery API için `@storyblok/api-client` paketini ve blokları render etmek için `@storyblok/react` paketini kullanır:

[inline-code-attrs-start title = 'Storyblok Paketlerini Yükleyin'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install @storyblok/react @storyblok/api-client
[inline-code-end]

API istemcisi, Storyblok'un Next.js rehberindeki gibi `src/lib/storyblok.js` içinde oluşturulur:

[inline-code-attrs-start title = 'src/lib/storyblok.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createApiClient } from '@storyblok/api-client';
import { defineStoryblokBlocks } from '@storyblok/react';

import Page from '@/components/Page';

export const apiClient = createApiClient({
    accessToken: process.env.STORYBLOK_DELIVERY_API_TOKEN,
    region: 'eu', // Storyblok alanınızın bölgesi: eu, us, ap, ca veya cn.
});

export const { StoryblokBlock } = defineStoryblokBlocks(() => ({
    components: {
        page: Page,
    },
}));
[inline-code-end]

`apiClient.stories.get`, bir hikâyenin tam slug'ını, sayısal kimliğini veya UUID'sini alır ve `data` ile `error` özelliklerine sahip bir nesne döndürür. Hikâye `data.story` içinde bulunur ve UUID'si `data.story.uuid` değeridir:

[inline-code-attrs-start title = 'Hikâye UUID\'sini Okuyun'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const { data, error } = await apiClient.stories.get('blog/my-first-post', {
    query: { version: 'published' },
});
if (error) {
    throw error;
}

const storyUuid = data.story.uuid;
[inline-code-end]

`version: 'published'`, hikâyenin yayınlanmış sürümünü döndürür. `version: 'draft'` talep etmek bir önizleme erişim token'ı gerektirir.

Daha eski `storyblok-js-client` paketini kullanan projeler, aynı hikâye nesnesini `storyblok.get('cdn/stories/blog/my-first-post', { version: 'published' })` çağrısından, `data.story` içinde alır.
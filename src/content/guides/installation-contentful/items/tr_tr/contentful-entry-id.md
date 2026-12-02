Her Contentful girdisinin `sys.id` özelliğinde benzersiz bir kimliği vardır. Contentful'un `sys` özellikleri düzenlenemez, bu nedenle bir editör girdinin slug'ını, başlığını veya başka bir alanını değiştirdiğinde kimlik aynı kalır. `sys.id` değerinin FastComments'e `urlId` olarak aktarılması, girdinin yorum dizisinin, girdinin slug'ı veya sitenin URL yapısı değiştiğinde bile girdiye bağlı kalmasını sağlar.

Bu kılavuzdaki örnekler, Node.js'de ve tarayıcıda çalışan Contentful'un JavaScript kütüphanesi olan `contentful` kullanır:

[inline-code-attrs-start title = 'Contentful Kütüphanesini Yükleyin'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install contentful
[inline-code-end]

Aşağıdaki modül bir Content Delivery API istemcisi oluşturur ve bir blog yazısı girdisini slug'ına göre arar. `slug` alanına sahip, kimliği `blogPost` olan bir içerik türü varsayar. Space kimliği ve Content Delivery API erişim token'ı ortam değişkenlerinden okunur.

[inline-code-attrs-start title = 'lib/contentful.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import * as contentful from 'contentful';

const client = contentful.createClient({
    space: process.env.CONTENTFUL_SPACE_ID,
    accessToken: process.env.CONTENTFUL_ACCESS_TOKEN,
});

export async function getPostBySlug(slug) {
    const entries = await client.getEntries({
        content_type: 'blogPost',
        'fields.slug': slug,
        limit: 1,
    });
    return entries.items[0];
}
[inline-code-end]

`getEntries`, eşleşen girdileri barındıran `items` dizisine sahip bir koleksiyon döndürür. Her girdi, kimliği içeren bir `sys` nesnesine ve içerik türünün alanlarının değerlerini içeren bir `fields` nesnesine sahiptir. Yukarıda döndürülen girdi için yorum dizisi kimliği `entry.sys.id`'dir, örneğin `5PeGS2SoZGSa4GuiQsigQu`.

Bu sorgu için geçerli olan Content Delivery API gereksinimleri:

- Sorgu `fields` üzerinde filtreleme yaptığında `content_type` gereklidir.
- Eşitlik filtresi `'fields.slug': slug`, uzun metin alanlarında (API türü `Text`) çalışmaz. Slug alanı kısa bir metin alanı (API türü `Symbol`) olmalıdır.
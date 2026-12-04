Bir `FeedPost` nesnesi, bir FastComments akışındaki (feed) bir gönderiyi temsil eder. Bir akış, kendi yorum dizilerine sahip gönderilerden oluşan ve Feed widget'ı tarafından render edilen bir akıştır. Her gönderinin bir yazarı, isteğe bağlı zengin içeriği, medyası ve bağlantıları vardır ve bir akışın filtrelenebilmesi için etiketlenebilir.

`FeedPost` nesnesinin yapısı aşağıdaki gibidir:

[inline-code-attrs-start title = 'FeedPost Yapısı'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface FeedPost {
    /** READONLY. Gönderileri listelerken bu id olarak döner. **/
    _id: string
    /** READONLY **/
    tenantId: string
    title?: string
    /** Gönderiyi oluşturan FastComments veya SSO kullanıcısının id'si. **/
    fromUserId?: string
    /** Ayarlanmadığında kullanıcıdan doldurulur. **/
    fromUserDisplayName?: string | null
    /** READONLY. Kullanıcıdan doldurulur. **/
    fromUserAvatar?: string | null
    /** Bir akışı filtrelemek için kullanılır. **/
    tags?: string[]
    /** Kendi kullanımınız için saklanır. Akışlar her zaman en yeniden eskiye doğru sıralanır. **/
    weight?: number
    /** Kendi kullanımınız için serbest biçimli anahtar/değer çiftleri. **/
    meta?: Record<string, string>
    /** Temizlenmiş (sanitized) HTML. **/
    contentHTML?: string
    media?: FeedPostMediaItem[]
    links?: FeedPostLink[]
    /** READONLY **/
    createdAt: string
    /** READONLY. Tepki türünden sayıya. **/
    reacts?: Record<string, number>
    /** READONLY **/
    commentCount?: number | null
}

interface FeedPostMediaItem {
    title?: string
    /** Tıklandığında medya öğesinin bağlandığı yer. **/
    linkUrl?: string
    /** Her rendition için bir kayıt. Widget en uygun olanı seçer. **/
    sizes: FeedPostMediaItemAsset[]
}

interface FeedPostMediaItemAsset {
    w: number
    h: number
    src: string
}

interface FeedPostLink {
    /** Bağlantı metni, örneğin "Hemen kaydol". **/
    text?: string
    /** Bağlantıyla birlikte gösterilen bir başlık. **/
    title?: string
    /** Bağlantıyla birlikte gösterilen bir açıklama. **/
    description?: string
    url?: string
}
[inline-code-end]

Notlar:

- Bu alanlardan bazıları `READONLY` olarak işaretlenmiştir - bunlar API tarafından döndürülür ancak ayarlanamaz.
- Bir gönderideki yorumlar, `urlId` değeri `post:` ve ardından gönderi id'si gelen normal yorumlardır. Bir gönderideki yorumları okumak veya oluşturmak için bu değeri Comment API ile birlikte kullanın.
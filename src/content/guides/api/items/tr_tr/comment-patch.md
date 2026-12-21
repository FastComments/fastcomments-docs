[api-resource-header-start name = 'Comment'; route = 'PATCH /api/v1/comments/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Bu API endpoint'i tek bir yorumu güncelleme yeteneği sağlar.

Notlar:

- Bu API, istenirse yorum widget'ını "canlı" olarak güncelleyebilir (bu, temel `creditsCost` değerini `1`'den `2`'ye çıkarır).
  - Bu, yorumların sayfalar arasında "canlı" olarak taşınmasını sağlayabilir (`urlId` değiştirilerek).
  - Taşımalar ek `2` kredi maliyetine tabidir çünkü sayfalar önceden hesaplanır ve bu CPU yoğun bir işlemdir.
- Oluşturma API'sinin aksine, bu API e-posta sağlanırsa sistemimizde otomatik olarak kullanıcı nesneleri OLUŞTURMAZ.
- Bu API aracılığıyla güncellenen yorumlar, istenirse yine de spam kontrolünden geçirilebilir.
- Özelştirme Kuralı (Customization Rule) yönetici sayfası üzerinden yapılandırılmışsa, maksimum yorum uzunluğu gibi yapılandırmalar burada da geçerli olacaktır.
- Kullanıcıların yorum metinlerini güncellemesine izin vermek için, istek gövdesinde yalnızca `comment` belirtebilirsiniz. Elde edilen `commentHTML` değerini biz oluştururuz.
  - Hem `comment` hem de `commentHTML` tanımlarsanız, HTML'i otomatik olarak oluşturmayız.
  - Kullanıcı yeni metninde bahsetmeler (mentions) veya hashtag'ler eklerse, bunlar yine de `POST` API'sindeki gibi işlenir.
- Bir yorumdaki `commenterEmail` değerini güncellerken, `userId` değerini de belirtmek en iyisidir. Aksi takdirde, bu e-postaya sahip kullanıcının tenant'ınıza ait olduğundan emin olmanız gerekir, aksi halde istek başarısız olur.
- Hedef yorum kilitliyse (`isLocked: true`), istek `code: 'locked'` ile reddedilir. Önce yorumun kilidini açın, güncelleyin, ardından isterseniz tekrar kilitleyin.


[inline-code-attrs-start title = 'Minimum Yorum PATCH cURL Örneği'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/comments/some-comment-id?tenantId=demo&API_KEY=DEMO_API_SECRET&isLive=true' \
  --header 'Content-Type: application/json' \
  --data '{
	"comment": "some-new-comment-text"
}'
[inline-code-end]

[inline-code-attrs-start title = 'Yorum PATCH İstek Yapısı'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface CommentPatchQueryParams {
    tenantId: string
    API_KEY: string
	/** Güncellemeyi yapan kullanıcı. İstenirse, yorumu düzenleyip düzenleyemeyeceğini kontrol etmek için kullanılabilir.  **/
    contextUserId?: string
	/** Yeni yorumun spam gibi görünüp görünmediğini kontrol edelim mi?  **/
    doSpamCheck?: 'true' | 'false'
	/** Yorum, aynı urlId'ye sahip yorum widget'ı örneklerini görüntüleyen kullanıcılara "canlı" olarak görünmeli mi? NOT: Kredi maliyetini 1'den 2'ye çıkarır. **/
    isLive?: 'true' | 'false'
}
[inline-code-end]

[inline-code-attrs-start title = 'Yorum PATCH Yanıt Yapısı'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface CommentPatchResponse {
    status: 'success' | 'failed'
    /** Başarısızlık durumunda dahil edilir. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id' | 'empty-comment' | 'comment-too-big' | 'hash-tags-readonly' | 'mentions-readonly' | 'invalid-user' | 'unauthorized' | 'invalid-date' | 'invalid-name' | 'invalid-name-is-email' | 'banned' | 'invalid-email' | 'invalid-input' | 'missing-id' | 'not-found' | 'locked'
    /** Başarısızlık durumunda dahil edilir. **/
    reason?: string
}
[inline-code-end]
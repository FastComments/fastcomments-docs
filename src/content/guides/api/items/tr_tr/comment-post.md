[api-resource-header-start name = 'Comment'; route = 'POST /api/v1/comments'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Bu API uç noktası, yorum oluşturma yeteneği sağlar.

Yaygın kullanım senaryoları özel arayüzler, entegrasyonlar veya içe aktarmalardır.

Notlar:

- Bu API, istenirse yorum widget'ını "canlı" olarak güncelleyebilir (bu, `creditsCost` değerini `1`'den `2`'ye çıkarır).
- Bu API, e-posta sağlanmışsa sistemimizde otomatik olarak kullanıcı nesneleri oluşturur.
- Farklı e-postalara ancak aynı kullanıcı adına sahip iki yorum kaydetmeye çalışmak, ikinci yorum için bir hatayla sonuçlanır.
- `parentId` belirtiyorsanız ve bir alt yorumun `notificationSentForParent` değeri false ise, **üst yorum için bildirimleri göndereceğiz**. Bu her saat yapılır (gönderilen e-posta sayısını azaltmak için bildirimleri toplu hale getiriyoruz).
- Kullanıcı oluştururken karşılama e-postaları veya yorum doğrulama e-postaları göndermek istiyorsanız, sorgu parametrelerinde `sendEmails` değerini `true` olarak ayarlayın.
- Bu API aracılığıyla oluşturulan yorumlar, yönetici uygulamasının Analitik ve Moderasyon sayfalarında görünür.
- Ayar açıksa, "kötü kelimeler" yorumcu adlarında ve yorum metinlerinde yine de maskelenir.
- Bu API aracılığıyla oluşturulan yorumlar, istenirse yine de spam açısından kontrol edilebilir.
- Özel Yönetim Kuralı (Customization Rule) yönetici sayfası aracılığıyla yapılandırılmışsa, maksimum yorum uzunluğu gibi yapılandırmalar burada da geçerli olacaktır.

Yorum widget'ında görüntülenecek gönderim için gereken minimum veri aşağıdaki gibidir:

[inline-code-attrs-start title = 'Minimum Yorum POST cURL Örneği'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&API_KEY=DEMO_API_SECRET&isLive=true' \
  --header 'Content-Type: application/json' \
  --data '{
	"approved": true,
	"comment": "some-comment",
	"commenterName": "some-commenter-name",
	"date": 1622644382148,
	"urlId": "some-place",
	"url": "https://exmaple.com/some-page",
	"verified": true
}'
[inline-code-end]

Daha gerçekçi bir istek şöyle görünebilir:

[inline-code-attrs-start title = 'Yorum POST cURL Örneği'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&API_KEY=DEMO_API_SECRET&isLive=true&doSpamCheck=true' \
  --header 'Content-Type: application/json' \
  --data '{
	"approved": true,
	"avatarSrc": "https://static.fastcomments.com/1605337537848-DSC_0841.JPG",
	"comment": "some-comment",
	"commenterName": "some-commenter-name",
	"commenterEmail": "fordperfect@spaceship.com",
	"date": 1622644382148,
	"isSpam": false,
	"locale": "en_us",
	"notificationSentForParent": true,
	"notificationSentForParentTenant": true,
	"reviewed": true,
	"urlId": "some-place",
	"url": "https://exmaple.com/some-page",
	"verified": true,
	"votes": 1,
	"votesUp": 2,
	"votesDown": 1,
	"ip": "123.456.789.000"
}'
[inline-code-end]

[inline-code-attrs-start title = 'Yorum POST İstek Yapısı'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface CommentPostQueryParams {
    tenantId: string
    API_KEY: string
    doSpamCheck?: 'true' | 'false'
	/** Aynı urlId'ye sahip yorum widget'ı örneklerini görüntüleyen kullanıcılara yorumun "canlı" olarak görünmesi gerekip gerekmediği. NOT: Kredi maliyetini 1'den 2'ye çıkarır. **/
    isLive?: 'true' | 'false'
    sendEmails?: 'true' | 'false'
    populateNotifications?: 'true' | 'false'
}
[inline-code-end]

[inline-code-attrs-start title = 'Yorum POST Yanıt Yapısı'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface CommentPostResponse {
    status: 'success' | 'failed'
    /** Başarısızlık durumunda dahil edilir. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id' | 'empty-comment' | 'comment-too-big' | 'hash-tags-readonly' | 'mentions-readonly' | 'invalid-user' | 'unauthorized' | 'invalid-date' | 'invalid-name' | 'invalid-name-is-email' | 'banned' | 'invalid-email';
    /** Başarısızlık durumunda dahil edilir. **/
    reason?: string
    /** Oluşturulan yorum. **/
    comment?: Comment
    /** İlişkili kullanıcı; daha önce var olmuş da olmayabilir. **/
    user?: User
}
[inline-code-end]
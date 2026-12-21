[api-resource-header-start name = 'TenantUser'; route = 'DELETE /api/v1/tenant-users/:id'; creditsCost = 5; creditsVary = true; api-resource-header-end]

Bu rota, bir `TenantUser` kaydını id ile silme işlevi sağlar.

Kullanıcının yorumlarını silmek, `deleteComments` sorgu parametresi ile mümkündür. Bu parametre true ise şunlara dikkat edin:

1. Kullanıcının tüm yorumları canlı olarak silinir.
2. Tüm __alt__ (artık yetim kalan) yorumlar, her yorumun ilişkili olduğu sayfa yapılandırmasına göre silinir veya anonimleştirilir. Örneğin, thread silme modu "anonymize" ise yanıtlar kalır ve kullanıcının yorumları anonimleştirilir. Bu yalnızca `commentDeleteMode` değeri `Remove` (varsayılan değer) olduğunda geçerlidir.
3. `creditsCost` değeri `10` olur.

### Anonimleştirilmiş Yorumlar

Kullanıcının yorumlarını koruyabilir, ancak `commentDeleteMode=1` ayarlayarak bunları yalnızca anonimleştirebilirsiniz.

Kullanıcının yorumları anonimleştirilirse aşağıdaki değerler null olarak ayarlanır:

    - commenterName
    - commenterEmail
    - avatarSrc
    - userId
    - anonUserId
    - mentions
    - badges

`isDeleted` ve `isDeletedUser` değeri `true` olarak ayarlanır.

Görüntüleme sırasında, yorum widget'ı kullanıcı adı için `DELETED_USER_PLACEHOLDER` (varsayılan: "[deleted]") ve yorum için `DELETED_CONTENT_PLACEHOLDER` değerini kullanır. Bunlar Widget Özelleştirme arayüzü üzerinden özelleştirilebilir.

### Örnekler

[inline-code-attrs-start title = 'TenantUser Silme cURL Örneği'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request DELETE \
  --url 'https://fastcomments.com/api/v1/tenant-users/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'TenantUser Silme İstek Yapısı'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
enum TenantUserCommentDeleteMode {
    Remove = 0, // varsayılan
    Anonymize = 1
}

interface TenantUserDeleteQueryParams {
    tenantId: string
    API_KEY: string
    /** Kullanıcının yorumlarını da silmek için bunu true olarak ayarlayabilirsiniz. Bu, kredi maliyetini iki katına çıkarır. **/
    deleteComments?: 'true' | 'false'
    /** Kullanıcının yorumlarının nasıl işleneceğini belirlemek için bunu istediğiniz gibi ayarlayabilirsiniz. **/
    commentDeleteMode?: TenantUserCommentDeleteMode
}
[inline-code-end]

[inline-code-attrs-start title = 'TenantUser Silme Yanıt Yapısı'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUserDeleteResponse {
    status: 'success' | 'failed'
    /** Başarısızlık durumunda dahil edilir. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'not-found' | 'unauthorized'
    /** Başarısızlık durumunda dahil edilir. **/
    reason?: string
}
[inline-code-end]
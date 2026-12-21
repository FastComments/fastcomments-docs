[api-resource-header-start name = 'AuditLog'; route = 'GET /api/v1/audit-logs'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Bu API, `skip`, `limit`, `before` ve `after` parametreleri tarafından sağlanan sayfalandırmayı kullanır. AuditLog kayıtları varsayılan olarak `1000`'lik sayfalar halinde, maksimum `limit` `10000` olacak şekilde, `when` ve `id`'ye göre sıralanarak döndürülür. Sayfalar büyüktür çünkü bu uç nokta genellikle geçmişi etkileşimli olarak sayfalamak için değil, dökmek için kullanılır.

Döndürülen her `100` kayıt için `1` kredi maliyeti vardır.

Varsayılan olarak, **en yeni öğeler önce gelecek şekilde** bir liste alırsınız. Bu sayede `skip=0` ile başlayarak yoklama yapabilir, tükettiğiniz son kaydı bulana kadar sayfalayabilirsiniz.

Alternatif olarak, en eskiden yeniye doğru sıralayabilir ve kayıt kalmayana kadar sayfalayabilirsiniz.

Sıralama, `order` parametresini `ASC` veya `DESC` olarak ayarlayarak yapılabilir. Varsayılan değer `DESC`'dir.

Tarihe göre sorgulama, milisaniyeli zaman damgaları olan `before` ve `after` ile mümkündür. `before` ve `after` DAHİL EDİCİ DEĞİLDİR ve her ikisi de tek başına kullanılabilir.

## Bir kişiye ne olduğunu bulma

Her olay, onu kimin gerçekleştirdiğini (`username`, `userId`, `ip`) ve ayrıca neyin üzerinde gerçekleştirildiğini kaydeder. `targetLabel`, o nesne için insan tarafından okunabilir bir etikettir, örneğin `jsmith (jsmith@example.com)`, ve `targetId` onun kimliğidir. Bir kişinin adını veya e-postasını biliyorsanız ancak kimliğini bilmiyorsanız, etiket üzerinde büyük/küçük harfe duyarsız alt dize eşleşmesi için `target` kullanın.

Silme işlemleri, olay anındaki etiketi yakalar, böylece kaldırılmış bir kullanıcı veya moderatör, temel kayıt silinmiş olsa bile tanımlanabilir.

## Yönetilen kiracılar

Kiracınız diğer kiracıları yönetiyorsa, kiracınızdan ve yönettiği her kiracıdan gelen olayları tek bir yanıtta döndürmek için `includeManagedTenants=true` ayarlayın. Döndürülen her kaydın `tenantId` değeri, hangi kiracıdan geldiğini söyler.

[inline-code-attrs-start title = 'AuditLog cURL Örneği'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/audit-logs?tenantId=demo&API_KEY=DEMO_API_SECRET&skip=0&order=ASC&before=123&after=456'
[inline-code-end]

[inline-code-attrs-start title = 'AuditLog İstek Yapısı'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface AuditLogsRequestQueryParams {
    tenantId: string
    API_KEY: string
    order?: 'ASC' | 'DESC'
    /** Maksimum 10000. Varsayılan 1000. **/
    limit?: number
    skip?: number
    before?: number
    after?: number
    /** Yalnızca bu kullanıcı adı tarafından gerçekleştirilen olaylar. **/
    username?: string
    /** Yalnızca bu IP adresinden gelen olaylar. **/
    ip?: string
    /** Yalnızca bu türdeki olaylar. **/
    crudType?: 'c' | 'r' | 'u' | 'd' | 'login'
    /** Yalnızca bu kaynak için olan olaylar, örn. User veya Moderator. **/
    resourceName?: string
    /** Yalnızca etkilenen nesnesi bu kimliğe sahip olan olaylar. **/
    targetId?: string
    /** Etkilenen nesnenin etiketi üzerinde büyük/küçük harfe duyarsız alt dize eşleşmesi. **/
    target?: string
    /** Bu kiracının yönettiği kiracılardan gelen olayları da döndür. **/
    includeManagedTenants?: boolean
}
[inline-code-end]

[inline-code-attrs-start title = 'AuditLog Yanıt Yapısı'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface AuditLogsResponse {
    status: 'success' | 'failed'
    /** Başarısızlık durumunda dahil edilir. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'invalid-limit' | 'invalid-skip'
    /** Başarısızlık durumunda dahil edilir. **/
    reason?: string
    /** Kayıtlar! **/
    auditLogs: AuditLog[]
}
[inline-code-end]
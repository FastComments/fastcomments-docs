[api-resource-header-start name = 'SSOUser'; route = 'DELETE /api/v1/sso-users/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Bu rota, tek bir SSO kullanıcısının kimliğine (id) göre silinmesini sağlar.

Bu kullanıcı için bir payload ile yorum widget'ının tekrar yüklenmesinin, kullanıcıyı sorunsuz bir şekilde yeniden oluşturacağını unutmayın.

Kullanıcının yorumlarını silmek, `deleteComments` sorgu parametresi ile mümkündür. Bu parametre true ise:

1. Kullanıcının tüm yorumları canlı olarak silinecektir.
2. Tüm __alt__ (artık yetim kalmış) yorumlar, her yorumun ilişkili olduğu sayfa yapılandırmasına göre silinecek veya anonimleştirilecektir. Örneğin, thread silme modu "anonymize" ise, yanıtlar kalacak ve kullanıcının yorumları anonimleştirilecektir. Bu yalnızca `commentDeleteMode` `Remove` olduğunda (varsayılan değer) geçerlidir.
3. `creditsCost` değeri `2` olur.

### Anonimleştirilmiş Yorumlar

`commentDeleteMode=1` ayarını yaparak kullanıcının yorumlarını koruyabilir ve yalnızca anonimleştirebilirsiniz.

Kullanıcının yorumları anonimleştirilirse aşağıdaki değerler null olarak ayarlanır:

    - commenterName
    - commenterEmail
    - avatarSrc
    - userId
    - anonUserId
    - mentions
    - badges

`isDeleted` ve `isDeletedUser` değeri `true` olarak ayarlanır.

Görüntüleme sırasında, yorum widget'ı kullanıcının adı için `DELETED_USER_PLACEHOLDER` (varsayılan: "[deleted]") ve yorum için `DELETED_CONTENT_PLACEHOLDER` kullanacaktır. Bunlar Widget Özelleştirme arayüzü aracılığıyla özelleştirilebilir.

### Örnekler

[inline-code-attrs-start title = 'SSOUser Silme cURL Örneği'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request DELETE \
  --url 'https://fastcomments.com/api/v1/sso-users/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'SSOUser Silme İstek Yapısı'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
enum SSOUserCommentDeleteMode {
    Remove = 0, // default
    Anonymize = 1
}

interface SSOUsersDeleteQueryParams {
    tenantId: string
    API_KEY: string
    /** You can set this to true to also delete the user's comments. This will double the credit cost. **/
    deleteComments?: 'true' | 'false'
    /** You can set this as desired to determine how to handle the user's comments. **/
    commentDeleteMode?: SSOUserCommentDeleteMode
}
[inline-code-end]

[inline-code-attrs-start title = 'SSOUser Silme Yanıt Yapısı'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface SSOUsersResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-id' | 'user-does-not-exist'
    /** Included on failure. **/
    reason?: string
    user?: SSOUser; // We return the removed user on success.
}
[inline-code-end]
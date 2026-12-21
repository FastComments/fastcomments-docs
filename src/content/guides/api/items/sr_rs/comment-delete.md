[api-resource-header-start name = 'Comment'; route = 'DELETE /api/v1/comments/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Овај API крајњи тачка омогућава брисање коментара.

Напомене:

- Овај API може ажурирати виџет за коментаре „уживо" ако је то жељено (ово повећава `creditsCost` са `1` на `2`).
- Овај API ће обрисати све подређене коментаре.
- Ако је циљани коментар закључан (`isLocked: true`), захтев се одбија са `code: 'locked'`. Прво откључајте коментар, а затим га обришите.

[inline-code-attrs-start title = 'Пример cURL захтева за брисање коментара'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request DELETE \
  --url 'https://fastcomments.com/api/v1/comments/some-comment-id?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json'
[inline-code-end]


[inline-code-attrs-start title = 'Структура захтева за брисање коментара'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface CommentDeleteQueryParams {
    tenantId: string
    API_KEY: string
	/** Корисник који врши ажурирање. По жељи може се користити за проверу да ли може да обрише коментар.  **/
    contextUserId?: string
	/** Да ли коментар треба обрисати „уживо" за кориснике који гледају инстанце виџета за коментаре са истим urlId. НАПОМЕНА: Удвостручава трошак кредита са 1 на 2. **/
    isLive?: 'true' | 'false'
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура одговора за брисање коментара'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface CommentDeleteResponse {
    status: 'success' | 'failed'
    /** Укључено у случају неуспеха. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-id' | 'not-found' | 'locked'
    /** Укључено у случају неуспеха. **/
    reason?: string
}
[inline-code-end]
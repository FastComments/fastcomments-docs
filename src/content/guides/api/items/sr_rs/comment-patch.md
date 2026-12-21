[api-resource-header-start name = 'Comment'; route = 'PATCH /api/v1/comments/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Овај API endpoint омогућава ажурирање једног коментара.

Напомене:

- Овај API може ажурирати comment widget „уживо" ако је то жељено (ово повећава основни `creditsCost` са `1` на `2`).
  - Ово може учинити миграцију коментара између страница „уживо" (променом `urlId`).
  - Миграције коштају додатних `2` кредита јер се странице унапред израчунавају и ово је интензивно за CPU.
- За разлику од create API-ја, овај API НЕЋЕ аутоматски креирати user објекте у нашем систему ако је email наведен.
- Коментари ажурирани преко овог API-ја и даље могу бити проверени за spam ако је то жељено.
- Конфигурација као што је максимална дужина коментара, ако је конфигурисана преко Customization Rule admin странице, примењује се и овде.
- Да бисте омогућили корисницима да ажурирају текст свог коментара, довољно је навести `comment` у телу захтева. Ми ћемо генерисати резултујући `commentHTML`.
  - Ако дефинишете и `comment` и `commentHTML`, HTML неће бити аутоматски генерисан.
  - Ако корисник дода mentions или hashtags у нови текст, они ће и даље бити обрађени као код `POST` API-ја.
- Када ажурирате `commenterEmail` на коментару, најбоље је навести и `userId`. У супротном, морате осигурати да корисник са овим email-ом припада вашем tenant-у, или ће захтев бити одбијен.
- Ако је циљни коментар закључан (`isLocked: true`), захтев се одбија са `code: 'locked'`. Прво откључајте коментар, ажурирајте га, па га затим поново закључајте ако је то жељено.


[inline-code-attrs-start title = 'Минимални cURL пример PATCH захтева за коментар'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/comments/some-comment-id?tenantId=demo&API_KEY=DEMO_API_SECRET&isLive=true' \
  --header 'Content-Type: application/json' \
  --data '{
	"comment": "some-new-comment-text"
}'
[inline-code-end]

[inline-code-attrs-start title = 'Структура PATCH захтева за коментар'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface CommentPatchQueryParams {
    tenantId: string
    API_KEY: string
	/** Корисник који врши ажурирање. По жељи може се користити за проверу да ли може да уреди коментар.  **/
    contextUserId?: string
	/** Да ли треба проверити да ли нови коментар личи на spam?  **/
    doSpamCheck?: 'true' | 'false'
	/** Да ли коментар треба да се појави „уживо" корисницима који гледају инстанце comment widget-а са истим urlId. НАПОМЕНА: Удвостручава трошак кредита са 1 на 2. **/
    isLive?: 'true' | 'false'
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура PATCH одговора за коментар'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface CommentPatchResponse {
    status: 'success' | 'failed'
    /** Укључено у случају неуспеха. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id' | 'empty-comment' | 'comment-too-big' | 'hash-tags-readonly' | 'mentions-readonly' | 'invalid-user' | 'unauthorized' | 'invalid-date' | 'invalid-name' | 'invalid-name-is-email' | 'banned' | 'invalid-email' | 'invalid-input' | 'missing-id' | 'not-found' | 'locked'
    /** Укључено у случају неуспеха. **/
    reason?: string
}
[inline-code-end]
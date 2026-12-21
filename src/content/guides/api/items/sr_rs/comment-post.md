[api-resource-header-start name = 'Comment'; route = 'POST /api/v1/comments'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Овај API крајњи тачак омогућава креирање коментара.

Уобичајени случајеви употребе су прилагођени кориснички интерфејси, интеграције или увози.

Напомене:

- Овај API може ажурирати виџет за коментаре „уживо" ако је то жељено (ово повећава `creditsCost` са `1` на `2`).
- Овај API ће аутоматски креирати корисничке објекте у нашем систему ако је адреса е-поште наведена.
- Покушај чувања два коментара са различитим адресама е-поште, али истим корисничким именом, резултоваће грешком за други коментар.
- Ако наводите `parentId`, а подређени коментар има `notificationSentForParent` постављено на false, **послаћемо обавештења за надређени коментар**. Ово се ради сваког сата (групишемо обавештења како бисмо смањили број послатих е-порука).
- Ако желите да шаљете добродошлице е-поруке приликом креирања корисника, или е-поруке за верификацију коментара, поставите `sendEmails` на `true` у параметрима упита.
- Коментари креирани преко овог API-ја ће се појавити на страницама Аналитика и Модерација у админ апликацији.
- „лоше речи" се и даље маскирају у именима коментатора и тексту коментара ако је то подешавање укључено.
- Коментари креирани преко овог API-ја се и даље могу проверавати на спам ако је то жељено.
- Конфигурација као што је максимална дужина коментара, ако је конфигурисана преко админ странице Customization Rule, примењује се и овде.

Минимални подаци потребни за слање који ће се приказати у виџету за коментаре су следећи:

[inline-code-attrs-start title = 'Пример минималног POST cURL захтева за коментар'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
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

Реалнији захтев може изгледати овако:

[inline-code-attrs-start title = 'Пример POST cURL захтева за коментар'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Структура POST захтева за коментар'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface CommentPostQueryParams {
    tenantId: string
    API_KEY: string
    doSpamCheck?: 'true' | 'false'
	/** Да ли коментар треба да се појави „уживо" корисницима који гледају инстанце виџета за коментаре са истим urlId. НАПОМЕНА: Удвостручује цену кредита са 1 на 2. **/
    isLive?: 'true' | 'false'
    sendEmails?: 'true' | 'false'
    populateNotifications?: 'true' | 'false'
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура POST одговора за коментар'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface CommentPostResponse {
    status: 'success' | 'failed'
    /** Укључено у случају неуспеха. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id' | 'empty-comment' | 'comment-too-big' | 'hash-tags-readonly' | 'mentions-readonly' | 'invalid-user' | 'unauthorized' | 'invalid-date' | 'invalid-name' | 'invalid-name-is-email' | 'banned' | 'invalid-email';
    /** Укључено у случају неуспеха. **/
    reason?: string
    /** Креирани коментар. **/
    comment?: Comment
    /** Повезани корисник, који је или није већ постојао. **/
    user?: User
}
[inline-code-end]
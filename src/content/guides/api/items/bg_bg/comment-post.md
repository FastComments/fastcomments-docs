[api-resource-header-start name = 'Comment'; route = 'POST /api/v1/comments'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Този API endpoint предоставя възможност за създаване на коментари.

Често срещани случаи на употреба са персонализирани UI, интеграции или импортиране.

Забележки:

- Този API може да обновява comment widget-а "на живо", ако е желано (това увеличава `creditsCost` от `1` на `2`).
- Този API автоматично създава user обекти в нашата система, ако е предоставен имейл.
- Опитът за запазване на два коментара с различни имейли, но с едно и също потребителско име, ще доведе до грешка за втория коментар.
- Ако задавате `parentId` и child коментар има `notificationSentForParent` като false, **ние ще изпратим известия за parent коментара**. Това се прави всеки час (групираме известията заедно, за да намалим броя на изпратените имейли).
- Ако искате да изпращате welcome имейли при създаване на потребители или имейли за потвърждение на коментари, задайте `sendEmails` на `true` в query параметрите.
- Коментарите, създадени чрез този API, ще се показват в страниците Analytics и Moderation на admin приложението.
- "Лошите думи" все още се маскират в имената на коментиращите и текста на коментара, ако настройката е включена.
- Коментарите, създадени чрез този API, все още могат да бъдат проверявани за спам, ако е желано.
- Конфигурация като максимална дължина на коментара, ако е настроена чрез страницата Customization Rule в admin, ще се прилага и тук.

Минималните данни, необходими за изпращане, които ще се показват в comment widget-а, са следните:

[inline-code-attrs-start title = 'Минимален пример за Comment POST с cURL'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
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

По-реалистична заявка може да изглежда така:

[inline-code-attrs-start title = 'Пример за Comment POST заявка с cURL'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Структура на Comment POST заявката'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface CommentPostQueryParams {
    tenantId: string
    API_KEY: string
    doSpamCheck?: 'true' | 'false'
	/** Дали коментарът да се показва "на живо" на потребителите, които разглеждат инстанции на comment widget-а със същия urlId. ЗАБЕЛЕЖКА: Удвоява цената в кредити от 1 на 2. **/
    isLive?: 'true' | 'false'
    sendEmails?: 'true' | 'false'
    populateNotifications?: 'true' | 'false'
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура на Comment POST отговора'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface CommentPostResponse {
    status: 'success' | 'failed'
    /** Включва се при неуспех. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id' | 'empty-comment' | 'comment-too-big' | 'hash-tags-readonly' | 'mentions-readonly' | 'invalid-user' | 'unauthorized' | 'invalid-date' | 'invalid-name' | 'invalid-name-is-email' | 'banned' | 'invalid-email';
    /** Включва се при неуспех. **/
    reason?: string
    /** Създаденият коментар. **/
    comment?: Comment
    /** Свързаният потребител, който може или не може вече да е съществувал. **/
    user?: User
}
[inline-code-end]
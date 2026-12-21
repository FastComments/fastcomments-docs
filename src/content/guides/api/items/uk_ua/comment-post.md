[api-resource-header-start name = 'Comment'; route = 'POST /api/v1/comments'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Цей API-ендпоінт надає можливість створювати коментарі.

Типові випадки використання — власні інтерфейси користувача, інтеграції або імпорт даних.

Примітки:

- Цей API може оновлювати віджет коментарів «наживо», якщо потрібно (це збільшує `creditsCost` з `1` до `2`).
- Цей API автоматично створює об'єкти користувачів у нашій системі, якщо вказано email.
- Спроба зберегти два коментарі з різними email, але однаковим іменем користувача, призведе до помилки для другого коментаря.
- Якщо ви вказуєте `parentId`, а у дочірнього коментаря `notificationSentForParent` має значення false, **ми надішлемо сповіщення для батьківського коментаря**. Це робиться щогодини (ми групуємо сповіщення разом, щоб зменшити кількість надісланих листів).
- Якщо ви хочете надсилати вітальні листи під час створення користувачів або листи для підтвердження коментарів, встановіть `sendEmails` у `true` у параметрах запиту.
- Коментарі, створені через цей API, відображатимуться на сторінках Analytics та Moderation в адмін-застосунку.
- «заборонені слова» все одно маскуються в іменах коментаторів та тексті коментарів, якщо відповідне налаштування увімкнено.
- Коментарі, створені через цей API, за бажанням все одно можуть перевірятися на спам.
- Конфігурація, наприклад максимальна довжина коментаря, якщо вона налаштована на сторінці адміністрування Customization Rule, застосовуватиметься і тут.

Мінімальні дані, необхідні для надсилання, які відображатимуться у віджеті коментарів, такі:

[inline-code-attrs-start title = 'Приклад мінімального POST-запиту коментаря через cURL'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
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

Більш реалістичний запит може виглядати так:

[inline-code-attrs-start title = 'Приклад POST-запиту коментаря через cURL'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Структура POST-запиту коментаря'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface CommentPostQueryParams {
    tenantId: string
    API_KEY: string
    doSpamCheck?: 'true' | 'false'
	/** Чи має коментар з'являтися «наживо» для користувачів, які переглядають екземпляри віджета коментарів з тим самим urlId. ПРИМІТКА: Подвоює вартість кредитів з 1 до 2. **/
    isLive?: 'true' | 'false'
    sendEmails?: 'true' | 'false'
    populateNotifications?: 'true' | 'false'
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура POST-відповіді коментаря'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface CommentPostResponse {
    status: 'success' | 'failed'
    /** Включається у разі помилки. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id' | 'empty-comment' | 'comment-too-big' | 'hash-tags-readonly' | 'mentions-readonly' | 'invalid-user' | 'unauthorized' | 'invalid-date' | 'invalid-name' | 'invalid-name-is-email' | 'banned' | 'invalid-email';
    /** Включається у разі помилки. **/
    reason?: string
    /** Створений коментар. **/
    comment?: Comment
    /** Пов'язаний користувач, який міг або не міг існувати раніше. **/
    user?: User
}
[inline-code-end]
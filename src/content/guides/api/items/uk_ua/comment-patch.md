[api-resource-header-start name = 'Comment'; route = 'PATCH /api/v1/comments/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Цей API-ендпоінт надає можливість оновлювати окремий коментар.

Примітки:

- Цей API може оновлювати віджет коментарів «наживо», якщо потрібно (це збільшує базовий `creditsCost` з `1` до `2`).
  - Це дозволяє «наживо» переносити коментарі між сторінками (змінюючи `urlId`).
  - Міграції коштують додаткові `2` кредити, оскільки сторінки попередньо розраховуються, і це інтенсивне навантаження на CPU.
- На відміну від API створення, цей API НЕ створюватиме автоматично об'єкти користувачів у нашій системі, якщо вказано email.
- Коментарі, оновлені через цей API, все ще можуть перевірятися на спам, якщо потрібно.
- Конфігурація, як-от максимальна довжина коментаря, якщо вона налаштована на сторінці адміністрування Customization Rule, застосовуватиметься і тут.
- Щоб дозволити користувачам оновлювати текст свого коментаря, достатньо вказати `comment` у тілі запиту. Ми згенеруємо результуючий `commentHTML`.
  - Якщо ви визначите і `comment`, і `commentHTML`, ми не генеруватимемо HTML автоматично.
  - Якщо користувач додасть згадки (mentions) або хештеги у новий текст, вони все одно будуть оброблені, як в API `POST`.
- При оновленні `commenterEmail` у коментарі найкраще також вказати `userId`. Інакше ви маєте переконатися, що користувач із цим email належить до вашого тенанта, інакше запит завершиться помилкою.
- Якщо цільовий коментар заблоковано (`isLocked: true`), запит буде відхилено з `code: 'locked'`. Спочатку розблокуйте коментар, оновіть його, а потім за потреби заблокуйте знову.


[inline-code-attrs-start title = 'Мінімальний приклад PATCH-запиту коментаря через cURL'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/comments/some-comment-id?tenantId=demo&API_KEY=DEMO_API_SECRET&isLive=true' \
  --header 'Content-Type: application/json' \
  --data '{
	"comment": "some-new-comment-text"
}'
[inline-code-end]

[inline-code-attrs-start title = 'Структура PATCH-запиту коментаря'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface CommentPatchQueryParams {
    tenantId: string
    API_KEY: string
	/** Користувач, який виконує оновлення. За потреби можна використати для перевірки, чи може він редагувати коментар.  **/
    contextUserId?: string
	/** Чи перевіряти, чи новий коментар виглядає як спам?  **/
    doSpamCheck?: 'true' | 'false'
	/** Чи має коментар з'являтися «наживо» для користувачів, які переглядають екземпляри віджета коментарів з тим самим urlId. ПРИМІТКА: Подвоює вартість у кредитах з 1 до 2. **/
    isLive?: 'true' | 'false'
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура PATCH-відповіді коментаря'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface CommentPatchResponse {
    status: 'success' | 'failed'
    /** Включається у разі помилки. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id' | 'empty-comment' | 'comment-too-big' | 'hash-tags-readonly' | 'mentions-readonly' | 'invalid-user' | 'unauthorized' | 'invalid-date' | 'invalid-name' | 'invalid-name-is-email' | 'banned' | 'invalid-email' | 'invalid-input' | 'missing-id' | 'not-found' | 'locked'
    /** Включається у разі помилки. **/
    reason?: string
}
[inline-code-end]
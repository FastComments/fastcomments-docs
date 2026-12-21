[api-resource-header-start name = 'Comment'; route = 'DELETE /api/v1/comments/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Цей API-ендпоінт надає можливість видаляти коментар.

Примітки:

- Цей API може оновлювати віджет коментарів «наживо», якщо це потрібно (це збільшує `creditsCost` з `1` до `2`).
- Цей API видаляє всі дочірні коментарі.
- Якщо цільовий коментар заблоковано (`isLocked: true`), запит відхиляється з `code: 'locked'`. Спочатку розблокуйте коментар, а потім видаляйте.

[inline-code-attrs-start title = 'Приклад cURL-запиту DELETE для Comment'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request DELETE \
  --url 'https://fastcomments.com/api/v1/comments/some-comment-id?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json'
[inline-code-end]


[inline-code-attrs-start title = 'Структура запиту DELETE для Comment'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface CommentDeleteQueryParams {
    tenantId: string
    API_KEY: string
	/** Користувач, який виконує оновлення. За бажанням можна використати для перевірки, чи може він видалити коментар.  **/
    contextUserId?: string
	/** Чи слід видаляти коментар «наживо» для користувачів, які переглядають екземпляри віджета коментарів з тим самим urlId. ПРИМІТКА: Подвоює вартість кредитів з 1 до 2. **/
    isLive?: 'true' | 'false'
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура відповіді DELETE для Comment'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface CommentDeleteResponse {
    status: 'success' | 'failed'
    /** Включається у разі помилки. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-id' | 'not-found' | 'locked'
    /** Включається у разі помилки. **/
    reason?: string
}
[inline-code-end]
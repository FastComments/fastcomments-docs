[api-resource-header-start name = 'Comment'; route = 'PATCH /api/v1/comments/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Этот API-эндпоинт предоставляет возможность обновить один комментарий.

Примечания:

- Этот API может обновлять виджет комментария «в реальном времени», если это необходимо (это увеличивает базовое значение `creditsCost` с `1` до `2`).
  - Это позволяет выполнять миграцию комментариев между страницами «в реальном времени» (изменение `urlId`).
  - Миграции стоят дополнительно `2` кредита, так как страницы предварительно рассчитываются, и это требует интенсивных затрат CPU.
- В отличие от API создания, этот API НЕ будет автоматически создавать объекты пользователей в нашей системе, если указан email.
- Комментарии, обновлённые через этот API, при желании всё равно могут проверяться на спам.
- Конфигурация, такая как максимальная длина комментария, если она настроена через страницу администрирования Customization Rule, будет применяться и здесь.
- Чтобы разрешить пользователям обновлять текст их комментария, достаточно указать `comment` в теле запроса. Мы сгенерируем итоговый `commentHTML`.
  - Если вы укажете и `comment`, и `commentHTML`, HTML не будет сгенерирован автоматически.
  - Если пользователь добавит упоминания или хэштеги в новый текст, они всё равно будут обработаны, как в `POST` API.
- При обновлении `commenterEmail` у комментария лучше также указать `userId`. В противном случае вы должны убедиться, что пользователь с этим email принадлежит вашему тенанту, иначе запрос завершится ошибкой.
- Если целевой комментарий заблокирован (`isLocked: true`), запрос отклоняется с `code: 'locked'`. Сначала разблокируйте комментарий, обновите его, затем при необходимости заблокируйте снова.


[inline-code-attrs-start title = 'Минимальный пример cURL-запроса PATCH комментария'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/comments/some-comment-id?tenantId=demo&API_KEY=DEMO_API_SECRET&isLive=true' \
  --header 'Content-Type: application/json' \
  --data '{
	"comment": "some-new-comment-text"
}'
[inline-code-end]

[inline-code-attrs-start title = 'Структура PATCH-запроса комментария'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface CommentPatchQueryParams {
    tenantId: string
    API_KEY: string
	/** Пользователь, выполняющий обновление. При желании может использоваться для проверки, что он может редактировать комментарий.  **/
    contextUserId?: string
	/** Следует ли проверять, не выглядит ли новый комментарий как спам?  **/
    doSpamCheck?: 'true' | 'false'
	/** Должен ли комментарий отображаться «в реальном времени» для пользователей, просматривающих экземпляры виджета комментария с тем же urlId. ПРИМЕЧАНИЕ: Увеличивает стоимость в кредитах с 1 до 2. **/
    isLive?: 'true' | 'false'
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура PATCH-ответа комментария'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface CommentPatchResponse {
    status: 'success' | 'failed'
    /** Включается при ошибке. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id' | 'empty-comment' | 'comment-too-big' | 'hash-tags-readonly' | 'mentions-readonly' | 'invalid-user' | 'unauthorized' | 'invalid-date' | 'invalid-name' | 'invalid-name-is-email' | 'banned' | 'invalid-email' | 'invalid-input' | 'missing-id' | 'not-found' | 'locked'
    /** Включается при ошибке. **/
    reason?: string
}
[inline-code-end]
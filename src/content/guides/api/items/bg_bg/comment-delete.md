[api-resource-header-start name = 'Comment'; route = 'DELETE /api/v1/comments/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Този API endpoint предоставя възможност за изтриване на коментар.

Забележки:

- Този API може да обнови коментарния уиджет "на живо", ако е желано (това увеличава `creditsCost` от `1` на `2`).
- Този API ще изтрие всички дъщерни коментари.
- Ако целевият коментар е заключен (`isLocked: true`), заявката се отхвърля с `code: 'locked'`. Първо отключете коментара, след което го изтрийте.

[inline-code-attrs-start title = 'Пример за Comment DELETE с cURL'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request DELETE \
  --url 'https://fastcomments.com/api/v1/comments/some-comment-id?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json'
[inline-code-end]


[inline-code-attrs-start title = 'Структура на Comment DELETE заявката'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface CommentDeleteQueryParams {
    tenantId: string
    API_KEY: string
	/** Потребителят, извършващ обновяването. При желание може да се използва за проверка дали може да изтрие коментара.  **/
    contextUserId?: string
	/** Дали коментарът да бъде изтрит "на живо" за потребителите, които разглеждат инстанции на коментарния уиджет със същия urlId. ЗАБЕЛЕЖКА: Удвоява цената в кредити от 1 на 2. **/
    isLive?: 'true' | 'false'
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура на Comment DELETE отговора'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface CommentDeleteResponse {
    status: 'success' | 'failed'
    /** Включва се при неуспех. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-id' | 'not-found' | 'locked'
    /** Включва се при неуспех. **/
    reason?: string
}
[inline-code-end]
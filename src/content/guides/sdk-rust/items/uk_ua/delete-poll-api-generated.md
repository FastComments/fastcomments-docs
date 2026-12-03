Видаляє опитування з коментаря разом з усіма поданими за нього голосами. Сам коментар залишається без змін.

## Параметри

| Назва | Тип | Обов'язково | Опис |
|------|------|----------|-------------|
| tenant_id | String | Так |  |
| comment_id | String | Так |  |

## Відповідь

Повертає: [`ApiEmptyResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/api_empty_response.rs)

## Приклад

[inline-code-attrs-start title = 'Приклад delete_poll'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let params = DeletePollParams {
    tenant_id: String::from("acme-corp-tenant"),
    comment_id: String::from("comment_a83f2b9c-4d1e-4f6a-8b2c-9e7d1f5a3c8b"),
};

let result = delete_poll(&configuration, params).await?;
[inline-code-end]
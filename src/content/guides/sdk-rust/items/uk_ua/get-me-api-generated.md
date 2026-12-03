Ідентифікує облікові дані, що використовуються: орендаря, до якого вони належать, а для OAuth-токенів — користувача, який їх авторизував.
Інтеграції використовують це для перевірки з'єднання та його позначення.

## Параметри

| Назва | Тип | Обов'язково | Опис |
|------|------|----------|-------------|
| tenant_id | String | Так |  |

## Відповідь

Повертає: [`GetMeResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_me_response.rs)

## Приклад

[inline-code-attrs-start title = 'Приклад get_me'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async fn demo() -> Result<(), Error> {
    let params = GetMeParams {
        tenant_id: String::from("acme-corp-tenant"),
    };

    let me_response: GetMeResponse = get_me(&configuration, params).await?;

    println!("{:?}", me_response);

    Ok(())
}
[inline-code-end]
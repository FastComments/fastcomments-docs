Идентифицира използваните идентификационни данни: наемателят, към който принадлежат, и, за OAuth токени, потребителят, който ги е авторизирал.
Интеграциите използват това, за да тестват връзка и да я етикетират.

## Параметри

| Име | Тип | Задължителен | Описание |
|------|------|----------|-------------|
| tenant_id | String | Да |  |

## Отговор

Връща: [`GetMeResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_me_response.rs)

## Пример

[inline-code-attrs-start title = 'Пример за get_me'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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
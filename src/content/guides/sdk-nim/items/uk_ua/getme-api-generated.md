Ідентифікує облікові дані, що використовуються: орендаря, до якого вони належать, і, для OAuth-токенів, користувача, який їх авторизував.
Інтеграції використовують це для перевірки з'єднання та його підпису.

## Параметри

| Назва | Тип | Обов'язково | Опис |
|------|------|----------|-------------|
| tenantId | string | Так |  |

## Відповідь

Повертає: [`Option[GetMeResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_me_response.nim)

## Приклад

[inline-code-attrs-start title = 'Приклад getMe'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getMe(
  tenantId = "my-tenant-123"
)

if response.isSome:
  let me = response.get()
  echo "Поточний користувач: ", me
else:
  echo "Не вдалося отримати інформацію про користувача: ", httpResponse.status
[inline-code-end]
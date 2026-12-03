Идентификује коришћене акредитиве: тенанта коме припадају и, за OAuth токене, корисника који их је ауторизовао.
Интеграције ово користе за тестирање везе и њено означавање.

## Параметри

| Назив | Тип | Обавезно | Опис |
|------|------|----------|-------------|
| tenantId | string | Да |  |

## Одговор

Враћа: [`Option[GetMeResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_me_response.nim)

## Пример

[inline-code-attrs-start title = 'getMe пример'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getMe(
  tenantId = "my-tenant-123"
)

if response.isSome:
  let me = response.get()
  echo "Current user: ", me
else:
  echo "Failed to fetch user info: ", httpResponse.status
[inline-code-end]
Določi uporabljeno poverilnico: najemnika, ki ji pripada, in pri žetonih OAuth uporabnika, ki jo je odobril.
Integracije to uporabljajo za testiranje povezave in njeno označevanje.

## Parametri

| Ime | Vrsta | Obvezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |

## Odgovor

Vrne: [`Option[GetMeResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_me_response.nim)

## Primer

[inline-code-attrs-start title = 'Primer getMe'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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
Identificeert de gebruikte credential: de tenant waartoe deze behoort en, voor OAuth tokens, de gebruiker die deze heeft geautoriseerd.
Integraties gebruiken dit om een verbinding te testen en te labelen.

## Parameters

| Naam | Type | Verplicht | Beschrijving |
|------|------|----------|-------------|
| tenantId | string | Ja |  |

## Response

Geeft terug: [`Option[GetMeResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_me_response.nim)

## Voorbeeld

[inline-code-attrs-start title = 'getMe Voorbeeld'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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
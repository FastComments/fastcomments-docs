Identifica la credenziale in uso: il tenant a cui appartiene e, per i token OAuth, l'utente che l'ha autorizzata.
Le integrazioni la usano per testare una connessione ed etichettarla.

## Parametri

| Nome | Tipo | Obbligatorio | Descrizione |
|------|------|----------|-------------|
| tenantId | string | Sì |  |

## Risposta

Restituisce: [`Option[GetMeResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_me_response.nim)

## Esempio

[inline-code-attrs-start title = 'Esempio di getMe'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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
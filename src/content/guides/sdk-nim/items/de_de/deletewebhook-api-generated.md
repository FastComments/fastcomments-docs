Abmeldungen (REST-Hook-Abmeldung). Nur Abonnements, die über diese API erstellt wurden, können hier gelöscht werden; im Dashboard verwaltete Webhooks werden im Dashboard bearbeitet.

## Parameter

| Name | Typ | Erforderlich | Beschreibung |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| id | string | Nein |  |

## Antwort

Gibt zurück: [`Option[APIEmptyResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_api_empty_response.nim)

## Beispiel

[inline-code-attrs-start title = 'deleteWebhook Beispiel'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.deleteWebhook(
  tenantId = "my-tenant-123",
  id = "webhook-abc-456"
)

if response.isSome:
  echo "Webhook erfolgreich gelöscht: ", response.get().status
else:
  echo "Anfrage fehlgeschlagen: ", httpResponse.status
[inline-code-end]
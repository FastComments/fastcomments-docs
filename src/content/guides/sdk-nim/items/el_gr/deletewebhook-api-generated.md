Διαγραφές συνδρομών (REST hook unsubscribe). Εδώ μπορούν να διαγραφούν μόνο συνδρομές που δημιουργήθηκαν μέσω αυτού του API· τα webhooks που διαχειρίζεται το dashboard επεξεργάζονται στο dashboard.

## Παράμετροι

| Όνομα | Τύπος | Απαιτείται | Περιγραφή |
|------|------|----------|-------------|
| tenantId | string | Ναι |  |
| id | string | Όχι |  |

## Απάντηση

Επιστρέφει: [`Option[APIEmptyResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_api_empty_response.nim)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα deleteWebhook'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.deleteWebhook(
  tenantId = "my-tenant-123",
  id = "webhook-abc-456"
)

if response.isSome:
  echo "Webhook deleted successfully: ", response.get().status
else:
  echo "Request failed: ", httpResponse.status
[inline-code-end]
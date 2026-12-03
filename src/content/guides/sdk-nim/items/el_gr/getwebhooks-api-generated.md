Εμφανίζει τα webhooks που έχουν ρυθμιστεί για τον tenant, τόσο τις γραμμές που διαχειρίζεται το dashboard όσο και τις συνδρομές μέσω API.

## Παράμετροι

| Όνομα | Τύπος | Απαραίτητο | Περιγραφή |
|------|------|----------|-------------|
| tenantId | string | Ναι |  |
| options | GetWebhooksOptions | Όχι |  |

## Απάντηση

Επιστρέφει: [`Option[GetWebhooksResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_webhooks_response.nim)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα getWebhooks'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (webhooksResponse, httpResponse) = client.getWebhooks(
  tenantId = "my-tenant-123",
  options = GetWebhooksOptions()
)

if webhooksResponse.isSome:
  let webhooks = webhooksResponse.get()
  echo "Found webhooks"
else:
  echo "Failed to fetch webhooks: ", httpResponse.status
[inline-code-end]
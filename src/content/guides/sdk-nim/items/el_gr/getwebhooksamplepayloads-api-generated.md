Πρόσφατα σχόλια ακριβώς στη μορφή που χρησιμοποιούν οι παραδόσεις webhook, για τη δημιουργία ενσωματώσεων (για παράδειγμα δείγματα δεδομένων Zapier). Κάθε event παραδίδει το ίδιο αντικείμενο σχολίου, οπότε το `event` χρειάζεται μόνο να είναι έγκυρο.

## Παράμετροι

| Όνομα | Τύπος | Απαιτείται | Περιγραφή |
|------|------|----------|-------------|
| tenantId | string | Ναι |  |
| options | GetWebhookSamplePayloadsOptions | Όχι |  |

## Απάντηση

Επιστρέφει: [`Option[GetWebhookSamplePayloadsResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_webhook_sample_payloads_response.nim)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα getWebhookSamplePayloads'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getWebhookSamplePayloads(
  tenantId = "my-tenant-123",
  options = GetWebhookSamplePayloadsOptions()
)

if response.isSome:
  let samplePayloads = response.get()
  echo "Sample payloads retrieved successfully"
  echo samplePayloads
else:
  echo "Failed to retrieve sample payloads"
  echo httpResponse.status
[inline-code-end]
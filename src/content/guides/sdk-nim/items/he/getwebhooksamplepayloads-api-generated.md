תגובות אחרונות בדיוק בצורה שבה משלוחי webhook משתמשים, לצורך בניית אינטגרציות (למשל נתוני דוגמה של
Zapier). כל אירוע משלח את אותו אובייקט תגובה, ולכן `event` רק צריך להיות תקף.

## פרמטרים

| שם | סוג | נדרש | תיאור |
|------|------|----------|-------------|
| tenantId | string | כן |  |
| options | GetWebhookSamplePayloadsOptions | לא |  |

## תגובה

מחזיר: [`Option[GetWebhookSamplePayloadsResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_webhook_sample_payloads_response.nim)

## דוגמה

[inline-code-attrs-start title = 'דוגמה ל-getWebhookSamplePayloads'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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
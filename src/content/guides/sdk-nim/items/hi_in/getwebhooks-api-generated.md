टेनेंट के लिए कॉन्फ़िगर किए गए वेबहुक्स की सूची बनाता है, जिसमें डैशबोर्ड-प्रबंधित पंक्तियाँ और API सब्सक्रिप्शन दोनों शामिल हैं।

## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenantId | string | हाँ |  |
| options | GetWebhooksOptions | नहीं |  |

## प्रतिक्रिया

रिटर्न करता है: [`Option[GetWebhooksResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_webhooks_response.nim)

## उदाहरण

[inline-code-attrs-start title = 'getWebhooks उदाहरण'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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
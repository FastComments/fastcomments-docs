अनसब्सक्राइब (REST hook unsubscribe)। केवल इस API के माध्यम से बनाई गई सब्सक्रिप्शन यहाँ से हटाई जा सकती हैं; डैशबोर्ड-प्रबंधित वेबहुक डैशबोर्ड में संपादित किए जाते हैं।

## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenantId | string | हाँ |  |
| id | string | नहीं |  |

## प्रतिक्रिया

रिटर्न करता है: [`Option[APIEmptyResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_api_empty_response.nim)

## उदाहरण

[inline-code-attrs-start title = 'deleteWebhook उदाहरण'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.deleteWebhook(
  tenantId = "my-tenant-123",
  id = "webhook-abc-456"
)

if response.isSome:
  echo "Webhook सफलतापूर्वक हटाया गया: ", response.get().status
else:
  echo "अनुरोध विफल रहा: ", httpResponse.status
[inline-code-end]
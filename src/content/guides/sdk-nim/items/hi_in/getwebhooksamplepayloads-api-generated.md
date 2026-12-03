वेबहुक डिलीवरी द्वारा उपयोग किए जाने वाले बिल्कुल उसी आकार में हालिया कमेंट्स, इंटीग्रेशन बनाने के लिए (उदाहरण के लिए Zapier
सैंपल डेटा)। हर इवेंट एक ही कमेंट ऑब्जेक्ट डिलीवर करता है, इसलिए `event` केवल वैध होना चाहिए।

## पैरामीटर्स

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenantId | string | हाँ |  |
| options | GetWebhookSamplePayloadsOptions | नहीं |  |

## प्रतिक्रिया

रिटर्न करता है: [`Option[GetWebhookSamplePayloadsResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_webhook_sample_payloads_response.nim)

## उदाहरण

[inline-code-attrs-start title = 'getWebhookSamplePayloads उदाहरण'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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
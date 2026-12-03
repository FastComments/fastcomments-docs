वेबहुक डिलीवरी में उपयोग होने वाले बिल्कुल उसी रूप में हालिया कमेंट्स, इंटीग्रेशन बनाने के लिए (उदाहरण के लिए Zapier
सैंपल डेटा)। हर इवेंट एक ही कमेंट ऑब्जेक्ट डिलीवर करता है, इसलिए `event` को केवल वैध होना चाहिए।

## पैरामीटर

| नाम | प्रकार | स्थान | आवश्यक | विवरण |
|------|------|----------|----------|-------------|
| tenantId | string | query | हाँ |  |
| event | string | query | नहीं |  |
| limit | number | query | नहीं |  |

## प्रतिक्रिया

लौटाता है: [`GetWebhookSamplePayloadsResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_webhook_sample_payloads_response.go)

## उदाहरण

[inline-code-attrs-start title = 'GetWebhookSamplePayloads उदाहरण'; type = 'go'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/fastcomments/fastcomments-go/client"
)

func main() {
	tenantId := "tenantId_example" // string | 
	event := openapiclient.WebhookEventName("comment-created") // WebhookEventName |  (optional)
	limit := float64(1.2) // float64 |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DefaultAPI.GetWebhookSamplePayloads(context.Background()).TenantId(tenantId).Event(event).Limit(limit).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DefaultAPI.GetWebhookSamplePayloads``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetWebhookSamplePayloads`: GetWebhookSamplePayloadsResponse
	fmt.Fprintf(os.Stdout, "Response from `DefaultAPI.GetWebhookSamplePayloads`: %v\n", resp)
}
[inline-code-end]
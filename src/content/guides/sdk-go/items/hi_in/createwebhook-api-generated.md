किसी URL को एक कमेंट इवेंट (REST hook subscribe) के लिए सब्सक्राइब करता है। उसी URL को उसी इवेंट और डोमेन के लिए दोबारा सब्सक्राइब करने पर मौजूदा सब्सक्रिप्शन वापस आती है। डिलीवरी HMAC से साइन की जाती हैं, webhooks गाइड देखें; लेगेसी `token` हेडर API सब्सक्रिप्शन को कभी नहीं भेजा जाता।

## पैरामीटर

| नाम | प्रकार | स्थान | आवश्यक | विवरण |
|------|------|----------|----------|-------------|
| tenantId | string | query | हाँ |  |

## प्रतिक्रिया

रिटर्न: [`CreateWebhookResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_create_webhook_response.go)

## उदाहरण

[inline-code-attrs-start title = 'CreateWebhook उदाहरण'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	createWebhookParams := *openapiclient.NewCreateWebhookParams("Url_example", openapiclient.WebhookEventName("comment-created")) // CreateWebhookParams | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DefaultAPI.CreateWebhook(context.Background()).TenantId(tenantId).CreateWebhookParams(createWebhookParams).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DefaultAPI.CreateWebhook``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// `CreateWebhook` से प्रतिक्रिया: CreateWebhookResponse
	fmt.Fprintf(os.Stdout, "Response from `DefaultAPI.CreateWebhook`: %v\n", resp)
}
[inline-code-end]
उपयोग में आने वाले क्रेडेंशियल की पहचान करता है: वह टेनेंट जिससे यह संबंधित है और, OAuth टोकन के मामले में, वह उपयोगकर्ता जिसने इसे अधिकृत किया।
इंटीग्रेशन इसका उपयोग कनेक्शन का परीक्षण करने और उसे लेबल करने के लिए करते हैं।

## पैरामीटर

| नाम | प्रकार | स्थान | आवश्यक | विवरण |
|------|------|----------|----------|-------------|
| tenantId | string | query | हाँ |  |

## प्रतिक्रिया

लौटाता है: [`GetMeResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_me_response.go)

## उदाहरण

[inline-code-attrs-start title = 'GetMe उदाहरण'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DefaultAPI.GetMe(context.Background()).TenantId(tenantId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DefaultAPI.GetMe``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// `GetMe` से प्रतिक्रिया: GetMeResponse
	fmt.Fprintf(os.Stdout, "Response from `DefaultAPI.GetMe`: %v\n", resp)
}
[inline-code-end]
किस विकल्प के लिए किसने वोट दिया। गुमनाम (Anonymous) पोल कभी उत्तर नहीं देते, केवल-एडमिन वाले पोल केवल एडमिन या मॉडरेटर के लिए उत्तर देते हैं।

## पैरामीटर

| नाम | प्रकार | स्थान | आवश्यक | विवरण |
|------|------|----------|----------|-------------|
| tenantId | string | path | हाँ |  |
| commentId | string | path | हाँ |  |
| urlId | string | query | नहीं |  |
| page | integer | query | नहीं |  |
| search | string | query | नहीं |  |
| sso | string | query | नहीं |  |

## प्रतिक्रिया

रिटर्न करता है: [`GetPollVoterNamesSuccessResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_poll_voter_names_success_response.go)

## उदाहरण

[inline-code-attrs-start title = 'GetPollVoters उदाहरण'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	commentId := "commentId_example" // string | 
	urlId := "urlId_example" // string |  (optional)
	page := int32(56) // int32 |  (optional)
	search := "search_example" // string |  (optional)
	sso := "sso_example" // string |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PublicAPI.GetPollVoters(context.Background(), tenantId, commentId).UrlId(urlId).Page(page).Search(search).Sso(sso).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PublicAPI.GetPollVoters``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPollVoters`: GetPollVoterNamesSuccessResponse
	fmt.Fprintf(os.Stdout, "Response from `PublicAPI.GetPollVoters`: %v\n", resp)
}
[inline-code-end]
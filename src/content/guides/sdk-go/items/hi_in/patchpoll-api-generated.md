पोल को उसकी गिनती बनाए रखते हुए उसी स्थान पर संपादित करें: प्रश्न बदलें, किसी विकल्प का लेबल बदलें, उसे बंद या फिर से खोलें,
या यह बदलें कि मतदाताओं को कौन देख सकता है। विकल्पों को id द्वारा संबोधित किया जाता है - उन्हें जोड़ने, हटाने या पुनर्व्यवस्थित करने के लिए, पूरी सूची PUT करें।

## पैरामीटर

| नाम | प्रकार | स्थान | आवश्यक | विवरण |
|------|------|----------|----------|-------------|
| tenantId | string | query | हाँ |  |
| commentId | string | path | हाँ |  |

## प्रतिक्रिया

लौटाता है: [`SavePollResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_save_poll_response.go)

## उदाहरण

[inline-code-attrs-start title = 'PatchPoll उदाहरण'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	commentPollPatch := *openapiclient.NewCommentPollPatch() // CommentPollPatch | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DefaultAPI.PatchPoll(context.Background(), commentId).TenantId(tenantId).CommentPollPatch(commentPollPatch).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DefaultAPI.PatchPoll``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `PatchPoll`: SavePollResponse
	fmt.Fprintf(os.Stdout, "Response from `DefaultAPI.PatchPoll`: %v\n", resp)
}
[inline-code-end]
वोट वापस लें। जिस विकल्प पर वोट दिया गया था, वह अपनी गिनती वापस प्राप्त करता है।

## पैरामीटर

| नाम | प्रकार | स्थान | आवश्यक | विवरण |
|------|------|----------|----------|-------------|
| tenantId | string | query | हाँ |  |
| id | string | path | हाँ |  |

## प्रतिक्रिया

लौटाता है: [`DeletePollVoteResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_delete_poll_vote_response.go)

## उदाहरण

[inline-code-attrs-start title = 'DeletePollVote उदाहरण'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	id := "id_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DefaultAPI.DeletePollVote(context.Background(), id).TenantId(tenantId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DefaultAPI.DeletePollVote``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// `DeletePollVote` से प्रतिक्रिया: DeletePollVoteResponse
	fmt.Fprintf(os.Stdout, "Response from `DefaultAPI.DeletePollVote`: %v\n", resp)
}
[inline-code-end]
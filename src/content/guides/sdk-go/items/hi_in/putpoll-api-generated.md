किसी कमेंट से पोल जोड़ें, या उसके पास पहले से मौजूद पोल की पूरी स्थिति सेट करें।

विकल्प id द्वारा मैच किए जाते हैं: किसी मौजूदा विकल्प की id के साथ भेजा गया विकल्प अपने वोट बरकरार रखता है (और नया लेबल तथा स्थान ले लेता है), बिना id भेजा गया विकल्प जोड़ दिया जाता है, और सूची से छूटे मौजूदा विकल्प उन पर डाले गए वोटों सहित हटा दिए जाते हैं।

वोट वाले पोल पर कोई मौजूदा विकल्प id न रखने से उन सभी को हटा दिया जाता है, इसलिए इसके लिए replaceVotes=true की आवश्यकता होती है।

## पैरामीटर

| नाम | प्रकार | स्थान | आवश्यक | विवरण |
|------|------|----------|----------|-------------|
| tenantId | string | query | हाँ |  |
| commentId | string | path | हाँ |  |
| replaceVotes | boolean | query | नहीं |  |

## प्रतिक्रिया

रिटर्न करता है: [`SavePollResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_save_poll_response.go)

## उदाहरण

[inline-code-attrs-start title = 'PutPoll उदाहरण'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	commentPollPutInput := *openapiclient.NewCommentPollPutInput("Question_example", []openapiclient.CommentPollOptionInput{*openapiclient.NewCommentPollOptionInput("Label_example")}) // CommentPollPutInput | 
	replaceVotes := true // bool |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DefaultAPI.PutPoll(context.Background(), commentId).TenantId(tenantId).CommentPollPutInput(commentPollPutInput).ReplaceVotes(replaceVotes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DefaultAPI.PutPoll``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `PutPoll`: SavePollResponse
	fmt.Fprintf(os.Stdout, "Response from `DefaultAPI.PutPoll`: %v\n", resp)
}
[inline-code-end]
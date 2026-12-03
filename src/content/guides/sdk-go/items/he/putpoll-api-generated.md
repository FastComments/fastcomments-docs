צרף סקר לתגובה, או הגדר את המצב המלא של הסקר שכבר קיים בה.

האפשרויות מותאמות לפי id: אפשרות שנשלחת עם ה-id של אפשרות קיימת שומרת על ההצבעות שלה (ומקבלת את
התווית והמיקום החדשים), אפשרות שנשלחת ללא id מתווספת, ואפשרויות קיימות שלא נכללו ברשימה
מוסרות יחד עם ההצבעות שניתנו להן.

אם לא נשמר אף id של אפשרות קיימת בסקר שיש בו הצבעות, כל ההצבעות יימחקו, ולכן נדרש replaceVotes=true.

## פרמטרים

| Name | Type | Location | Required | Description |
|------|------|----------|----------|-------------|
| tenantId | string | query | Yes |  |
| commentId | string | path | Yes |  |
| replaceVotes | boolean | query | No |  |

## תגובה

מחזיר: [`SavePollResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_save_poll_response.go)

## דוגמה

[inline-code-attrs-start title = 'דוגמת PutPoll'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
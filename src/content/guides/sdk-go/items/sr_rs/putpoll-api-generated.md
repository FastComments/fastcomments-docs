Прикачите анкету на коментар или поставите целокупно стање анкете коју већ има.

Опције се упарују по id: опција послата са id постојеће опције задржава своје гласове (и добија нову ознаку и позицију), опција послата без id се додаје, а постојеће опције изостављене са листе се уклањају заједно са гласовима даним на њих.

Ако се на анкети која има гласове не задржи ниједан постојећи id опције, сви гласови се бришу, тако да је за то потребно replaceVotes=true.

## Параметри

| Назив | Тип | Локација | Обавезно | Опис |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |
| commentId | string | path | Да |  |
| replaceVotes | boolean | query | Не |  |

## Одговор

Враћа: [`SavePollResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_save_poll_response.go)

## Пример

[inline-code-attrs-start title = 'PutPoll пример'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
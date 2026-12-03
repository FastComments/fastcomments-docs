Οι μεμονωμένες ψήφοι πίσω από τα αθροιστικά στοιχεία μιας ψηφοφορίας, με τις παλαιότερες πρώτες.

Μια ψηφοφορία ανήκει σε ένα σχόλιο, οπότε οι ψήφοι διαβάζονται πάντα μία ψηφοφορία τη φορά - το commentId είναι υποχρεωτικό. Αυτό
διατηρεί κάθε ερώτημα στα ευρετήρια που η συλλογή ήδη διαθέτει.

Τηρεί την ιδιωτικότητα της ψηφοφορίας: οι ψήφοι μιας ανώνυμης ψηφοφορίας δεν μπορούν να διαβαστούν (poll-anonymous), ούτε εδώ ούτε μέσω id.

## Παράμετροι

| Όνομα | Τύπος | Τοποθεσία | Υποχρεωτικό | Περιγραφή |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ναι |  |
| commentId | string | query | Ναι |  |
| voterId | string | query | Όχι |  |
| optionId | string | query | Όχι |  |
| skip | integer | query | Όχι |  |

## Απάντηση

Επιστρέφει: [`GetPollVotesResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_poll_votes_response.go)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα GetPollVotes'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	voterId := "voterId_example" // string |  (optional)
	optionId := "optionId_example" // string |  (optional)
	skip := int32(56) // int32 |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DefaultAPI.GetPollVotes(context.Background()).TenantId(tenantId).CommentId(commentId).VoterId(voterId).OptionId(optionId).Skip(skip).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DefaultAPI.GetPollVotes``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPollVotes`: GetPollVotesResponse
	fmt.Fprintf(os.Stdout, "Response from `DefaultAPI.GetPollVotes`: %v\n", resp)
}
[inline-code-end]
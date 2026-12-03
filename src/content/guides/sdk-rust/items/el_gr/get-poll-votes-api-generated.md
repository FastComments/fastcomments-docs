Οι μεμονωμένες ψήφοι πίσω από τα αθροιστικά στοιχεία μιας δημοσκόπησης, με τη σειρά από την παλαιότερη.

Μια δημοσκόπηση ανήκει σε ένα σχόλιο, οπότε οι ψήφοι διαβάζονται πάντα μία δημοσκόπηση τη φορά - το commentId είναι υποχρεωτικό. Αυτό
διατηρεί κάθε ερώτημα στα ευρετήρια που έχει ήδη η συλλογή.

Σεβόται το απόρρητο της δημοσκόπησης: οι ψήφοι μιας ανώνυμης δημοσκόπησης δεν μπορούν να διαβαστούν (poll-anonymous), ούτε εδώ ούτε μέσω id.

## Παράμετροι

| Όνομα | Τύπος | Υποχρεωτικό | Περιγραφή |
|------|------|----------|-------------|
| tenant_id | String | Ναι |  |
| comment_id | String | Ναι |  |
| voter_id | String | Όχι |  |
| option_id | String | Όχι |  |
| skip | i32 | Όχι |  |

## Απάντηση

Επιστρέφει: [`GetPollVotesResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_poll_votes_response.rs)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα get_poll_votes'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let params = GetPollVotesParams {
    tenant_id: "acme-corp-tenant".to_string(),
    comment_id: "comment_8f3a92b1".to_string(),
    voter_id: Some("user_4d7e21c9".to_string()),
    option_id: None,
    skip: Some(0),
};

let response: GetPollVotesResponse = get_poll_votes(&configuration, params).await?;

if response.status == "success" {
    for vote in response.votes {
        println!("Voter {} chose option {}", vote.voter_id, vote.option_id);
    }
}
[inline-code-end]
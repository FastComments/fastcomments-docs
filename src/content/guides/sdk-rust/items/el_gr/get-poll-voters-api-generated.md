Ποιος ψήφισε σε ποια επιλογή. Οι ανώνυμες δημοσκοπήσεις δεν απαντούν ποτέ, οι δημοσκοπήσεις μόνο για διαχειριστές απαντούν μόνο για διαχειριστή ή συντονιστή.

## Παράμετροι

| Όνομα | Τύπος | Απαιτείται | Περιγραφή |
|------|------|----------|-------------|
| tenant_id | String | Ναι |  |
| comment_id | String | Ναι |  |
| url_id | String | Όχι |  |
| page | i32 | Όχι |  |
| search | String | Όχι |  |
| sso | String | Όχι |  |

## Απάντηση

Επιστρέφει: [`GetPollVoterNamesSuccessResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_poll_voter_names_success_response.rs)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα get_poll_voters'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let params = GetPollVotersParams {
    tenant_id: "acme-corp-tenant".to_string(),
    comment_id: "comment-4f8a2b".to_string(),
    url_id: Some("news/article".to_string()),
    page: Some(1),
    search: Some("jane".to_string()),
    sso: None,
};

let voters: GetPollVoterNamesSuccessResponse = get_poll_voters(&configuration, params).await?;

for voter in voters.voters.iter() {
    println!("Voter: {}", voter.name);
}
[inline-code-end]
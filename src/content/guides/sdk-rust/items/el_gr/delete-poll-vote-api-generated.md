Ανάκληση ψήφου. Η επιλογή στην οποία δόθηκε επαναφέρει το σύνολο ψήφων της.

## Παράμετροι

| Όνομα | Τύπος | Απαιτείται | Περιγραφή |
|------|------|----------|-------------|
| tenant_id | String | Ναι |  |
| id | String | Ναι |  |

## Απάντηση

Επιστρέφει: [`DeletePollVoteResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/delete_poll_vote_response.rs)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα delete_poll_vote'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let params = DeletePollVoteParams {
    tenant_id: String::from("acme-corp-tenant"),
    id: String::from("poll-vote-84a1f9c2"),
};

let response: DeletePollVoteResponse = delete_poll_vote(&configuration, params).await?;

if response.status == ApiStatus::Success {
    println!("Poll vote deleted: {:?}", response.poll);
} else {
    eprintln!("Failed to delete poll vote");
}
[inline-code-end]
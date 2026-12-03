## Παράμετροι

| Όνομα | Τύπος | Απαιτείται | Περιγραφή |
|------|------|----------|-------------|
| tenant_id | String | Ναι |  |
| comment_id | String | Ναι |  |

## Απάντηση

Επιστρέφει: [`GetPollResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_poll_response.rs)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα get_poll'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let params = GetPollParams {
    tenant_id: String::from("acme-corp-tenant"),
    comment_id: String::from("comment_7f3d9a2b"),
};

let poll_response = get_poll(&configuration, params).await?;

println!("Poll status: {:?}", poll_response.status);

if let Some(poll) = poll_response.poll {
    println!("Question: {}", poll.question);
    for option in poll.options {
        println!("Option: {} ({} votes)", option.label, option.votes);
    }
    println!("Total votes: {}", poll.total_votes);
}
[inline-code-end]
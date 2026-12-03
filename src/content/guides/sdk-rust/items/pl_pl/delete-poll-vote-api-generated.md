Cofnij głos. Opcja, na którą został oddany, odzyskuje swój wynik.

## Parametry

| Nazwa | Typ | Wymagane | Opis |
|------|------|----------|-------------|
| tenant_id | String | Tak |  |
| id | String | Tak |  |

## Odpowiedź

Zwraca: [`DeletePollVoteResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/delete_poll_vote_response.rs)

## Przykład

[inline-code-attrs-start title = 'Przykład delete_poll_vote'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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
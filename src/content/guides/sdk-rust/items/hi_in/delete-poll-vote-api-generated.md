एक वोट वापस लें। जिस विकल्प पर वह दिया गया था, उसकी गिनती वापस मिल जाती है।

## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenant_id | String | हाँ |  |
| id | String | हाँ |  |

## प्रतिक्रिया

रिटर्न: [`DeletePollVoteResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/delete_poll_vote_response.rs)

## उदाहरण

[inline-code-attrs-start title = 'delete_poll_vote उदाहरण'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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
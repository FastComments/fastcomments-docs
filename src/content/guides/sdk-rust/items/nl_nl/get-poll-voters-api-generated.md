Wie op welke optie heeft gestemd. Anonieme polls geven nooit antwoord, polls die alleen voor admins zijn geven alleen antwoord voor een admin of moderator.

## Parameters

| Naam | Type | Verplicht | Beschrijving |
|------|------|----------|-------------|
| tenant_id | String | Ja |  |
| comment_id | String | Ja |  |
| url_id | String | Nee |  |
| page | i32 | Nee |  |
| search | String | Nee |  |
| sso | String | Nee |  |

## Response

Geeft terug: [`GetPollVoterNamesSuccessResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_poll_voter_names_success_response.rs)

## Voorbeeld

[inline-code-attrs-start title = 'get_poll_voters Voorbeeld'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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
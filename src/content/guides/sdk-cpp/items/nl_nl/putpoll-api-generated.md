Voeg een poll toe aan een comment, of stel de volledige status in van de poll die deze al heeft.

Opties worden gematcht op id: een optie die wordt verzonden met de id van een bestaande optie behoudt zijn stemmen (en krijgt het nieuwe label en de nieuwe positie), een optie die zonder id wordt verzonden wordt toegevoegd, en bestaande opties die niet in de lijst staan worden verwijderd, samen met de op hen uitgebrachte stemmen.

Als er geen bestaande optie-ids overblijven op een poll waarop stemmen zijn uitgebracht, worden alle stemmen verwijderd, dus dat vereist replaceVotes=true.

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| tenantId | string | Yes |  |
| commentId | string | Yes |  |
| commentPollPutInput | CommentPollPutInput | Yes |  |
| replaceVotes | bool | No |  |

## Response

Geeft terug: [`SavePollResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/SavePollResponse.h)

## Example

[inline-code-attrs-start title = 'putPoll Voorbeeld'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
CommentPollPutInput pollInput;
pollInput.setAnswerId(U("answer-4821"));

api->putPoll(
    utility::string_t(U("my-tenant-123")),
    utility::string_t(U("comment-987654321")),
    pollInput,
    boost::optional<bool>(false)
).then([](pplx::task<std::shared_ptr<SavePollResponse>> task) {
    try {
        auto response = task.get();
        if (response->status == U("success")) {
            ucout << U("Poll vote saved successfully") << std::endl;
        }
    } catch (const std::exception& e) {
        ucout << U("Error: ") << e.what() << std::endl;
    }
});
[inline-code-end]
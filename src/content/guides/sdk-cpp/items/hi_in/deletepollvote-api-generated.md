वोट वापस लें (Retract)। जिस विकल्प पर वोट डाला गया था, वह अपनी गिनती वापस प्राप्त कर लेता है।

## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenantId | string | हाँ |  |
| id | string | हाँ |  |

## प्रतिक्रिया

लौटाता है: [`DeletePollVoteResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/DeletePollVoteResponse.h)

## उदाहरण

[inline-code-attrs-start title = 'deletePollVote उदाहरण'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t pollVoteId = U("vote-987654321");

api->deletePollVote(tenantId, pollVoteId)
    .then([](std::shared_ptr<DeletePollVoteResponse> response) {
        if (response->status == U("success")) {
            std::cout << U("Poll vote deleted successfully") << std::endl;
        } else {
            std::cout << U("Failed to delete poll vote") << std::endl;
        }
    })
    .wait();
[inline-code-end]
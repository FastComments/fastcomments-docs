पोल को उसकी गिनती बनाए रखते हुए उसी स्थान पर संपादित करें: प्रश्न बदलें, किसी विकल्प का लेबल बदलें, उसे बंद या फिर से खोलें,
या बदलें कि मतदाताओं को कौन देख सकता है। विकल्पों को id द्वारा संबोधित किया जाता है - उन्हें जोड़ने, हटाने या पुनर्व्यवस्थित करने के लिए, पूरी सूची PUT करें।

## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenantId | string | हाँ |  |
| commentId | string | हाँ |  |
| commentPollPatch | CommentPollPatch | हाँ |  |

## प्रतिक्रिया

लौटाता है: [`SavePollResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/SavePollResponse.h)

## उदाहरण

[inline-code-attrs-start title = 'patchPoll उदाहरण'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t commentId = U("comment-8f3a2b1c");

CommentPollPatch pollPatch;
pollPatch.setVoteCount(5);
pollPatch.setUserVote(U("option-1"));

api->patchPoll(tenantId, commentId, pollPatch).then([](std::shared_ptr<SavePollResponse> response) {
    if (response->getStatus() == U("success")) {
        ucout << U("Poll updated successfully") << std::endl;
    } else {
        ucout << U("Failed to update poll") << std::endl;
    }
});
[inline-code-end]
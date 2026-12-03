पोल पर वोट दर्ज करें, या किसी मौजूदा वोट को दूसरे विकल्प पर स्थानांतरित करें। एक मतदाता का प्रति पोल अधिकतम एक वोट होता है, इसलिए उसी मतदाता के लिए इसे फिर से कॉल करने पर नया वोट जोड़ने के बजाय उनका वोट स्थानांतरित हो जाता है।

यह साइट की पोल सेटिंग्स का पालन करता है: यदि वोटिंग केवल लॉग-इन उपयोगकर्ताओं के लिए सेट है, तो केवल anonUserId वाला वोट अस्वीकार कर दिया जाता है, और गुमनाम वोट प्रति IP प्रति पोल दर-सीमित (rate limited) होते हैं।

## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenantId | string | हाँ |  |
| createPollVoteBody | CreatePollVoteBody | हाँ |  |

## प्रतिक्रिया

लौटाता है: [`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreatePollVoteResponse.h)

## उदाहरण

[inline-code-attrs-start title = 'createPollVote उदाहरण'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
CreatePollVoteBody pollVoteBody;
pollVoteBody.setPollId(U("poll-abc123"));
pollVoteBody.setOptionId(U("option-456"));
pollVoteBody.setVisitorId(U("visitor-7890"));

api->createPollVote(U("my-tenant-123"), pollVoteBody)
    .then([](std::shared_ptr<CreatePollVoteResponse> response)
    {
        if (response->getStatus() == U("success"))
        {
            std::wcout << U("Vote recorded successfully.") << std::endl;
        }
        else
        {
            std::wcout << U("Vote failed.") << std::endl;
        }
    })
    .wait();
[inline-code-end]
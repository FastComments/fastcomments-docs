Гласајте на анкети или преместите постојећи глас на другу опцију. Гласач има највише један глас по
анкети, тако да поновно позивање за истог гласача премешта његов глас уместо да додаје нови.

Ово поштује подешавања анкете сајта: ако је гласање ограничено само на пријављене кориснике, глас са само
anonUserId се одбија, а анонимни гласови су ограничени по IP адреси по анкети.

## Параметри

| Назив | Тип | Обавезно | Опис |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| createPollVoteBody | CreatePollVoteBody | Да |  |

## Одговор

Враћа: [`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreatePollVoteResponse.h)

## Пример

[inline-code-attrs-start title = 'createPollVote пример'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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
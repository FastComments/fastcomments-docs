Проголосуйте в опитуванні або перемістіть наявний голос на інший варіант. У виборця може бути не більше одного голосу на
опитування, тому повторний виклик для того самого виборця переміщує його голос, а не додає новий.

Це дотримується налаштувань опитувань сайту: якщо голосування дозволено лише для авторизованих користувачів, голос лише з
anonUserId буде відхилено, а анонімні голоси обмежуються за частотою за IP на кожне опитування.

## Параметри

| Назва | Тип | Обов'язково | Опис |
|------|------|----------|-------------|
| tenantId | string | Так |  |
| createPollVoteBody | CreatePollVoteBody | Так |  |

## Відповідь

Повертає: [`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreatePollVoteResponse.h)

## Приклад

[inline-code-attrs-start title = 'Приклад createPollVote'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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
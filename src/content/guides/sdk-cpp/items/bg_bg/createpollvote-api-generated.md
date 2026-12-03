Записва глас на анкета или премества съществуващ на друга опция. Гласоподавател има най-много един глас на
анкета, така че повторно извикване за същия гласоподавател премества неговия глас, вместо да добавя нов.

Спазва настройките на сайта за анкети: ако гласуването е разрешено само за влезли потребители, глас само с
anonUserId се отхвърля, а анонимните гласове имат ограничение на скоростта по IP на анкета.

## Параметри

| Име | Тип | Задължителен | Описание |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| createPollVoteBody | CreatePollVoteBody | Да |  |

## Отговор

Връща: [`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreatePollVoteResponse.h)

## Пример

[inline-code-attrs-start title = 'Пример за createPollVote'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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
            std::wcout << U("Гласът е записан успешно.") << std::endl;
        }
        else
        {
            std::wcout << U("Гласуването е неуспешно.") << std::endl;
        }
    })
    .wait();
[inline-code-end]
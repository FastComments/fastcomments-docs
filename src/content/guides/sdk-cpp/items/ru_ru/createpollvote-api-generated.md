Проголосуйте в опросе или переместите существующий голос на другой вариант. У избирателя не более одного голоса на
опрос, поэтому повторный вызов для того же избирателя перемещает его голос, а не добавляет новый.

Действие подчиняется настройкам опросов сайта: если голосование разрешено только авторизованным пользователям, голос с
одним только anonUserId будет отклонён, а анонимные голоса ограничиваются по частоте на IP на каждый опрос.

## Параметры

| Имя | Тип | Обязательный | Описание |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| createPollVoteBody | CreatePollVoteBody | Да |  |

## Ответ

Возвращает: [`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreatePollVoteResponse.h)

## Пример

[inline-code-attrs-start title = 'Пример createPollVote'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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
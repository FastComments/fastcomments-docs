Прикрепите опрос к комментарию или задайте полное состояние опроса, который уже есть у комментария.

Варианты сопоставляются по id: вариант, отправленный с id существующего варианта, сохраняет свои голоса (и получает новую метку и позицию), вариант без id добавляется, а существующие варианты, отсутствующие в списке, удаляются вместе с отданными за них голосами.

Если на опросе с голосами не оставить ни одного id существующего варианта, все они будут удалены, поэтому в этом случае требуется replaceVotes=true.

## Параметры

| Имя | Тип | Обязательный | Описание |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| commentId | string | Да |  |
| commentPollPutInput | CommentPollPutInput | Да |  |
| replaceVotes | bool | Нет |  |

## Ответ

Возвращает: [`SavePollResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/SavePollResponse.h)

## Пример

[inline-code-attrs-start title = 'Пример putPoll'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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
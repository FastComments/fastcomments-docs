Прикачване на анкета към коментар или задаване на пълното състояние на анкетата, която вече има.

Опциите се съпоставят по id: опция, изпратена с id на съществуваща опция, запазва своите гласове (и приема новия етикет и позиция), опция, изпратена без id, се добавя, а съществуващите опции, които липсват в списъка, се премахват заедно с подадените за тях гласове.

Ако не се запази нито един съществуващ id на опция в анкета, която има гласове, всички те се изтриват, затова това изисква replaceVotes=true.

## Параметри

| Име | Тип | Задължителен | Описание |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| commentId | string | Да |  |
| commentPollPutInput | CommentPollPutInput | Да |  |
| replaceVotes | bool | Не |  |

## Отговор

Връща: [`SavePollResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/SavePollResponse.h)

## Пример

[inline-code-attrs-start title = 'Пример за putPoll'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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
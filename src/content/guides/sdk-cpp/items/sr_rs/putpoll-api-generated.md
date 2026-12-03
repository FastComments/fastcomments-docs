Прикачите анкету на коментар или поставите целокупно стање анкете коју већ има.

Опције се упарују по id: опција послата са id постојеће опције задржава своје гласове (и добија нову ознаку и позицију), опција послата без id се додаје, а постојеће опције које нису укључене у листу се уклањају заједно са гласовима даним на њих.

Ако не задржите ниједан постојећи id опције на анкети која има гласове, сви они се бришу, тако да то захтева replaceVotes=true.

## Параметри

| Назив | Тип | Обавезно | Опис |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| commentId | string | Да |  |
| commentPollPutInput | CommentPollPutInput | Да |  |
| replaceVotes | bool | Не |  |

## Одговор

Враћа: [`SavePollResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/SavePollResponse.h)

## Пример

[inline-code-attrs-start title = 'putPoll пример'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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
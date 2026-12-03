Редагуйте опитування на місці, зберігаючи його підрахунки: змініть запитання, перейменуйте варіант, закрийте або знову відкрийте його,
або змініть, хто може бачити голосуючих. Варіанти адресуються за id — щоб додати, видалити або змінити їх порядок, надішліть PUT із повним списком.

## Параметри

| Назва | Тип | Обов'язково | Опис |
|------|------|----------|-------------|
| tenantId | string | Так |  |
| commentId | string | Так |  |
| commentPollPatch | CommentPollPatch | Так |  |

## Відповідь

Повертає: [`SavePollResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/SavePollResponse.h)

## Приклад

[inline-code-attrs-start title = 'Приклад patchPoll'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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
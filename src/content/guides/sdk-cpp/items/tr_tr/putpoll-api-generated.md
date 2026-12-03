Bir ankete yorum ekleyin veya zaten sahip olduğu anketin tüm durumunu ayarlayın.

Seçenekler id'ye göre eşleştirilir: mevcut bir seçeneğin id'si ile gönderilen seçenek oylarını korur (ve yeni etiketi ile konumunu alır), id olmadan gönderilen bir seçenek eklenir ve listede yer almayan mevcut seçenekler, üzerlerine yapılan oylarla birlikte kaldırılır.

Oyu olan bir ankette mevcut seçenek id'lerinin hiçbirini tutmamak, tümünü siler, bu nedenle replaceVotes=true gereklidir.

## Parametreler

| Name | Type | Required | Description |
|------|------|----------|-------------|
| tenantId | string | Yes |  |
| commentId | string | Yes |  |
| commentPollPutInput | CommentPollPutInput | Yes |  |
| replaceVotes | bool | No |  |

## Yanıt

Döndürür: [`SavePollResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/SavePollResponse.h)

## Örnek

[inline-code-attrs-start title = 'putPoll Örneği'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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
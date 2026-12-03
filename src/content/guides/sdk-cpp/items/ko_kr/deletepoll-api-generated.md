댓글에서 투표를 제거하며, 해당 투표에 대한 모든 투표 기록도 함께 삭제합니다. 댓글 자체는 그대로 유지됩니다.

## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenantId | string | 예 |  |
| commentId | string | 예 |  |

## 응답

반환값: [`APIEmptyResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/APIEmptyResponse.h)

## 예제

[inline-code-attrs-start title = 'deletePoll 예제'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t commentId = U("comment-9f8e7d6c");

api->deletePoll(tenantId, commentId)
    .then([](std::shared_ptr<APIEmptyResponse> response) {
        if (response) {
            std::cout << U("Poll deleted successfully") << std::endl;
        } else {
            std::cout << U("Failed to delete poll") << std::endl;
        }
    })
    .wait();
[inline-code-end]
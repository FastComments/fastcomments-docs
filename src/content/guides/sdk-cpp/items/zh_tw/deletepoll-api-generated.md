從留言中移除投票，並刪除其上所有已投的票。留言本身則保持不變。

## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| commentId | string | 是 |  |

## 回應

回傳：[`APIEmptyResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/APIEmptyResponse.h)

## 範例

[inline-code-attrs-start title = 'deletePoll 範例'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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
原地編輯投票並保留其票數統計：更改問題、重新標記選項、關閉或重新開放投票，或更改誰可以查看投票者。選項透過 id 來定位 - 若要新增、移除或重新排序選項，請 PUT 完整清單。

## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| commentId | string | 是 |  |
| commentPollPatch | CommentPollPatch | 是 |  |

## 回應

回傳：[`SavePollResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/SavePollResponse.h)

## 範例

[inline-code-attrs-start title = 'patchPoll 範例'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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
將投票附加到留言上，或設定其已有投票的完整狀態。

選項是透過 id 進行比對：帶有現有選項 id 的選項會保留其票數（並採用新的標籤與位置），沒有 id 的選項會被新增，而未包含在清單中的現有選項則會連同投給它們的票數一併移除。

在已有票數的投票上不保留任何現有選項 id 會刪除所有票數，因此需要 replaceVotes=true。

## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| commentId | string | 是 |  |
| commentPollPutInput | CommentPollPutInput | 是 |  |
| replaceVotes | bool | 否 |  |

## 回應

回傳：[`SavePollResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/SavePollResponse.h)

## 範例

[inline-code-attrs-start title = 'putPoll 範例'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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
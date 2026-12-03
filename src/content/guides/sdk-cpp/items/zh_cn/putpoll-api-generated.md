将投票附加到评论，或设置其已有投票的完整状态。

选项通过 id 进行匹配：发送带有现有选项 id 的选项会保留其投票数（并采用新的标签和位置），发送不带 id 的选项会被添加，而列表中未包含的现有选项将连同其投票一起被删除。

在已有投票的投票中不保留任何现有选项 id 会删除所有投票，因此需要设置 replaceVotes=true。

## 参数

| 名称 | 类型 | 必填 | 描述 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| commentId | string | 是 |  |
| commentPollPutInput | CommentPollPutInput | 是 |  |
| replaceVotes | bool | 否 |  |

## 响应

返回：[`SavePollResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/SavePollResponse.h)

## 示例

[inline-code-attrs-start title = 'putPoll 示例'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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
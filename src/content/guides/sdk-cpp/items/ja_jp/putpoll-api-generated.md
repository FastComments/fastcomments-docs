コメントに投票(ポール)を添付したり、既に添付されている投票の完全な状態を設定します。

選択肢は id によって照合されます: 既存の選択肢の id を持つ選択肢が送信された場合、その投票数は保持され(新しいラベルと位置が適用され)、id のない選択肢は追加され、リストに含まれていない既存の選択肢は、それに対して投じられた投票とともに削除されます。

投票が存在する投票で既存の選択肢の id を一切保持しない場合、それらはすべて削除されるため、replaceVotes=true が必要です。

## パラメータ

| 名前 | 型 | 必須 | 説明 |
|------|------|----------|-------------|
| tenantId | string | はい |  |
| commentId | string | はい |  |
| commentPollPutInput | CommentPollPutInput | はい |  |
| replaceVotes | bool | いいえ |  |

## レスポンス

戻り値: [`SavePollResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/SavePollResponse.h)

## 例

[inline-code-attrs-start title = 'putPoll の例'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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
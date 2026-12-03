投票の集計を保持したまま、その場で投票を編集します: 質問の変更、選択肢のラベル変更、投票の締め切り・再開、投票者の閲覧権限の変更などが可能です。選択肢は id で指定されます - 選択肢の追加、削除、並べ替えを行うには、完全なリストを PUT してください。

## パラメータ

| 名前 | 型 | 必須 | 説明 |
|------|------|----------|-------------|
| tenantId | string | はい |  |
| commentId | string | はい |  |
| commentPollPatch | CommentPollPatch | はい |  |

## レスポンス

戻り値: [`SavePollResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/SavePollResponse.h)

## 例

[inline-code-attrs-start title = 'patchPoll の例'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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
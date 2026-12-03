집계 값을 유지한 채 투표를 그 자리에서 편집합니다: 질문 변경, 옵션 라벨 변경, 투표 종료 또는 재개, 투표자를 볼 수 있는 대상 변경 등이 가능합니다. 옵션은 id로 지정됩니다 - 옵션을 추가, 삭제 또는 재정렬하려면 전체 목록을 PUT으로 전송하세요.

## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenantId | string | 예 |  |
| commentId | string | 예 |  |
| commentPollPatch | CommentPollPatch | 예 |  |

## 응답

반환값: [`SavePollResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/SavePollResponse.h)

## 예제

[inline-code-attrs-start title = 'patchPoll 예제'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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
사용자 정의 JavaScript는 모든 워크스페이스와 언어를 포함하여 프로젝트 전체에 적용됩니다. 일부 아티클에만 댓글을 표시하려면 [2단계](#document360-add-javascript)의 코드에서 `shouldShowComments` 함수를 교체하세요. 이 함수는 아티클의 경로를 전달받아 댓글을 표시하면 `true`, 숨기면 `false`를 반환합니다.

아티클의 slug는 URL의 마지막 세그먼트입니다. 예를 들어, `docs.example.com/docs/set-up-billing`의 slug는 `set-up-billing`입니다.

#### 아티클 제외하기

[inline-code-attrs-start title = '선택한 아티클의 댓글 숨기기'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    var excludedSlugs = ['terms-of-service', 'release-notes'];
    return excludedSlugs.indexOf(path.split('/').pop()) === -1;
}
[inline-code-end]

#### 선택한 아티클만 포함하기

[inline-code-attrs-start title = '선택한 아티클에만 댓글 표시'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    var includedSlugs = ['set-up-billing', 'troubleshooting'];
    return includedSlugs.indexOf(path.split('/').pop()) !== -1;
}
[inline-code-end]

#### 특정 워크스페이스로 댓글 제한하기

워크스페이스가 두 개 이상인 프로젝트에서는 아티클 URL에 워크스페이스의 slug가 포함될 수 있습니다. 예: `docs.example.com/v1/docs/set-up-billing`. `/v1/`을(를) 해당 워크스페이스의 경로 세그먼트로 교체하세요:

[inline-code-attrs-start title = '하나의 워크스페이스에 댓글 표시'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    return path.indexOf('/v1/') !== -1;
}
[inline-code-end]

`Connections` > `Integrations`의 `Code inclusion/exclusion conditions`는 통합(integration)에 적용됩니다. `JavaScript` 탭의 코드에는 적용되지 않습니다.
템플릿 편집기에서 Lesson 페이지를 연 상태에서:

1. 왼쪽 사이드바에서 `Lesson Body` 섹션을 선택합니다.
2. `Add Content`를 클릭하고 콘텐츠 유형으로 `Code`를 선택합니다.
3. 다음 코드를 Code 블록에 붙여넣습니다.
4. `Save`를 클릭합니다.

[code-example-start config = {}; title = 'Kajabi 댓글 코드'; isFunctional = false; code-example-end]

스니펫에 `tenantId: 'demo'`가 포함되어 있다면 FastComments에 로그인되어 있지 않은 것입니다. 로그인 후 스니펫을 다시 복사하거나, `demo`를 본인의 테넌트 ID로 교체하세요.

이 코드는 코스의 모든 강의 페이지에 렌더링됩니다. `urlId`가 설정되지 않은 경우 위젯은 현재 페이지의 주소를 스레드 식별자로 사용하므로, 각 강의마다 별도의 댓글 스레드가 생성됩니다.
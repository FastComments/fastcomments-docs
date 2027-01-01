1. Podpage 대시보드에서 `Pages`로 이동하여 댓글이 표시될 사용자 정의 페이지를 엽니다. 새 페이지를 만들려면 `Pages` > `Add Custom Page`로 이동하여 `Page Title`을 입력합니다.
2. 페이지 콘텐츠 편집기에서 `<>` 버튼을 클릭하여 HTML 소스 보기로 전환합니다.
3. 댓글이 표시될 위치, 예를 들어 페이지의 마지막 문단 뒤에 다음 코드를 붙여넣습니다:

[code-example-start config = {}; title = 'FastComments Podpage 코드'; code-example-end]

4. `Save`를 클릭합니다.
5. 웹사이트에서 페이지를 확인하여 댓글 위젯이 나타나는지 확인합니다.

FastComments에 로그인되어 있다면, 위 스니펫에 귀하의 테넌트 ID가 포함되어 있습니다. 스니펫의 테넌트 ID가 `demo`인 경우, 로그인 후 이 페이지를 새로고침하거나 `demo`를 귀하의 테넌트 ID로 교체하세요.

페이지 편집기에서 `Draft Mode`가 켜져 있으면 기존 페이지의 변경 사항이 초안으로 저장됩니다. 방문자에게 표시하려면 `Publish`를 클릭하세요.

스니펫에는 위젯이 렌더링되는 요소와 이를 로드하는 스크립트가 모두 포함되어 있습니다. 페이지의 `Custom Javascript Code` 필드나 `Design` > `Advanced Design`의 사이트 전체 `Custom Code` 패널에 추가할 내용은 없습니다.
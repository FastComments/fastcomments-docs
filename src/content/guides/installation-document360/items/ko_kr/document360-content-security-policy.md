Document360에는 지식 베이스 사이트가 로드할 수 있는 외부 리소스를 제한하는 선택적 콘텐츠 보안 정책(CSP) 설정이 있습니다. 이 설정이 활성화된 경우 정책에 FastComments 도메인을 추가하세요. 활성화되어 있지 않다면 변경할 필요가 없습니다.

1. 지식 베이스 포털에서 `Settings` > `Knowledge base site` > `Security`로 이동합니다.
2. `Script source` 필드에 `https://cdn.fastcomments.com`을 추가합니다.
3. `Frame source` 필드에 `https://fastcomments.com`을 추가합니다.
4. `Save`를 클릭합니다.

한 필드에 여러 도메인을 입력할 때는 쉼표로 구분합니다.

EU 리전의 FastComments 계정의 경우 대신 `https://cdn-eu.fastcomments.com` 및 `https://eu.fastcomments.com`을 사용하세요.

위젯이 나타나지 않으면 문서 페이지에서 브라우저 개발자 콘솔을 열고 `Content-Security-Policy`가 언급된 메시지가 있는지 확인하세요.
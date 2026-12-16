Neocities는 모든 페이지에 `Content-Security-Policy` 헤더를 전송합니다. 이 헤더는 페이지가 로드하고 접근할 수 있는 외부 리소스를 제한합니다.

2026년 10월 31일까지는 무료 계정의 정책이 스크립트가 다른 웹사이트에서 데이터를 요청하는 것과 폼이 다른 웹사이트로 제출하는 것을 차단했습니다. 이 두 기능 중 하나에 의존하는 댓글 위젯은 무료 계정에서 작동하지 않았습니다.

해당 날짜 이후로 무료 계정은 완화된 정책을 사용합니다:

[inline-code-attrs-start title = '무료 계정을 위한 Neocities Content-Security-Policy'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
content-security-policy: upgrade-insecure-requests; default-src 'unsafe-inline' 'unsafe-eval' 'self' data: blob: *
[inline-code-end]

FastComments 코드는 `cdn.fastcomments.com`에서 하나의 스크립트를 로드하고 `fastcomments.com`에서 제공되는 iframe에 댓글 섹션을 렌더링합니다. 이 정책은 두 가지 모두 허용합니다. Supporter 플랜이나 사이트 변경이 필요하지 않습니다.

댓글 섹션이 나타나지 않으면, 페이지에서 브라우저 개발자 콘솔을 열고 `Content-Security-Policy`를 언급하는 메시지가 있는지 확인하세요.
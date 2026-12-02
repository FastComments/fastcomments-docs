Duda의 사용자 정의 코드 가이드라인에서는 사용자 정의 코드를 추가하기 전에 사이트를 백업하고, 별도의 테스트 페이지에서 먼저 코드를 테스트할 것을 권장합니다.

Duda의 미리보기는 HTTPS를 통해 실행됩니다. FastComments 코드는 HTTPS를 통해 스크립트를 로드하므로 미리보기 및 편집기와 호환됩니다.

편집기의 iframe 외부에서 페이지를 미리 보려면 편집기 링크를 다음 형식으로 변경하세요. 여기서 `xxxxx`는 편집기 링크의 사이트 식별자입니다:

[inline-code-attrs-start title = 'Duda 미리보기 URL'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://my.duda.co/site/xxxxx/page?preview=true
[inline-code-end]

댓글 스레드는 페이지 URL로 식별됩니다. 미리보기 URL에서 생성된 스레드는 게시된 페이지의 스레드와 별개이므로, 게시된 사이트에서 최종 결과를 확인하세요.

Duda 지원팀은 사용자 정의 코드 문제를 다루지 않습니다. 댓글 위젯에 문제가 있는 경우 FastComments 지원팀에 문의하세요.
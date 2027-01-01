Elementor의 HTML 위젯은 HTML, CSS, JavaScript를 지원하며 무료 Elementor 플러그인에 포함되어 있습니다([HTML 위젯](https://elementor.com/help/html-widget/)). 이를 사용하면 FastComments 플러그인 없이 랜딩 페이지와 같은 개별 페이지에 댓글을 추가할 수 있습니다.

기본적으로 관리자만 HTML 위젯을 사용할 수 있습니다. 이 설정은 Elementor의 Role Manager에서 변경할 수 있습니다.

1. Elementor 편집기에서 페이지를 엽니다.
2. 위젯 패널에서 `HTML` 위젯을 댓글이 표시될 위치로 드래그합니다.
3. 다음 코드를 `HTML Code` 필드에 붙여넣습니다:

[code-example-start config = {}; title = 'FastComments Elementor 코드'; code-example-end]

페이지를 게시하거나, 이미 게시된 경우 업데이트합니다.

FastComments에 로그인되어 있다면 위 스니펫에 귀하의 테넌트 ID가 포함되어 있습니다. 스니펫의 테넌트 ID가 `demo`인 경우, 로그인 후 이 페이지를 새로고침하거나 `demo`를 [귀하의 테넌트 ID](https://fastcomments.com/auth/my-account/get-acct-code)로 교체하세요.

#### 댓글 스레드

스니펫은 페이지 URL을 기준으로 댓글 스레드를 식별하므로, 동일한 코드를 여러 페이지에 붙여넣어도 각 페이지마다 고유한 스레드가 생성됩니다. URL이 변경되어도 스레드를 유지하려면 설정에서 [URL ID](/guide-customizations-and-configuration.html#url-id)를 지정하고 각 페이지마다 다른 값을 사용하세요.

#### 페이지당 하나의 방법만 사용

HTML 위젯은 WordPress 댓글 섹션을 제거하지 않습니다. 페이지에 WordPress 댓글 섹션도 함께 표시되는 경우, 페이지 설정에서 `Allow Comments`를 비활성화하세요.

FastComments 플러그인을 통해 댓글이 표시되는 게시물에는 스니펫을 추가하지 마세요. 플러그인은 WordPress 게시물 ID를 기준으로 스레드를 식별하고 스니펫은 페이지 URL을 기준으로 식별하므로, 두 방식이 서로 다른 스레드를 표시하게 됩니다. 또한 플러그인의 예약된 동기화는 스니펫을 통해 작성된 댓글을 WordPress 데이터베이스로 복사하지 않습니다.
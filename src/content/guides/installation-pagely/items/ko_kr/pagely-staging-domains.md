FastComments 위젯은 계정의 [도메인 구성 페이지](https://fastcomments.com/auth/my-account/configure-domains)에 등록된 도메인에서만 로드됩니다. 사이트가 열리는 모든 도메인을 추가하세요. 프로덕션, 스테이징, 프리뷰 호스트명을 모두 포함합니다.

#### 프리뷰 URL

기본 도메인이 없는 앱은 프리뷰 모드에서 `*.pressdns.com` 하위 도메인으로 제공되며, 프리뷰 URL에서는 모든 캐싱이 비활성화됩니다([프리뷰 모드 이해하기](https://support.pagely.com/hc/en-us/articles/360034968292-Understanding-Preview-Mode)). 프리뷰 URL에서 FastComments를 테스트하려면 도메인 구성 페이지에 해당 호스트명을 추가하세요.

#### 스테이징 사이트

Pagely 스테이징 사이트는 자체 기본 도메인을 가진 별도의 앱으로, 일반적으로 `staging.example.com`과 같은 하위 도메인입니다([스테이징 환경 만들기](https://support.pagely.com/hc/en-us/articles/115001622571-Creating-a-Staging-Environment)). 도메인 구성 페이지에 스테이징 도메인을 추가하세요.

[Pagely Sync](https://support.pagely.com/hc/en-us/articles/203115924-Cloning-WordPress-Sites-with-Pagely-Sync)는 파일과 데이터베이스를 모두 복사하므로, 프로덕션에서 복제된 스테이징 사이트는 FastComments 플러그인 설정과 플러그인을 FastComments 계정에 연결하는 토큰을 그대로 유지합니다. 플러그인은 WordPress 게시물 ID로 각 스레드를 식별하기 때문에 스테이징 사이트는 프로덕션과 동일한 댓글 스레드를 로드합니다.

버전 3.20.0부터 플러그인은 사이트가 연결되었던 주소와 다른 주소에서 실행되고 있음을 감지합니다. 해당 사이트에서 댓글과 사용자 동기화를 중지하고 WordPress 관리자 화면에 세 가지 선택지가 있는 알림을 표시합니다:

- `This is a copy`: 동기화는 꺼진 상태로 유지되며 이 사이트에서는 댓글이 읽기 전용입니다. 스테이징 사이트에 사용하세요.
- `The site moved`: 연결이 이 주소로 이동하고 여기서 동기화가 재개됩니다. 이전 주소의 사이트는 동기화가 중지됩니다.
- `This is a new site`: 사이트가 FastComments에서 연결 해제되고 설정이 다시 시작됩니다. WordPress의 댓글은 유지됩니다.

관리자가 선택하기 전까지는 스테이징 사이트 방문자가 여전히 댓글을 작성할 수 있으며, 해당 댓글은 프로덕션 사이트에 표시됩니다. 예외는 WordPress가 `production` 이외의 환경 유형을 보고하는 사이트입니다. 그런 사이트에서는 선택이 이루어지기 전까지 댓글이 읽기 전용입니다. 새 스테이징 주소로 복제할 때마다 `This is a copy`를 선택하세요.

주소와 관계없이 사이트를 일시 중지 상태로 유지하려면 `wp-config.php`에 `define('FASTCOMMENTS_SAFE_MODE', true);`를 추가하세요. 해당 줄을 제거할 때까지 동기화는 꺼진 상태로 유지되며 댓글은 읽기 전용입니다.

#### 도메인 별칭

사이트가 Atomic에서 앱의 `Domains` 탭에 추가된 추가 도메인으로 응답하는 경우([Atomic에서 도메인 별칭 추가하기](https://support.pagely.com/hc/en-us/articles/200237610-Adding-Domain-Aliases-in-Atomic)), 예를 들어 `www.example.com`과 같은 경우 도메인 구성 페이지에 각 별칭도 추가하세요.
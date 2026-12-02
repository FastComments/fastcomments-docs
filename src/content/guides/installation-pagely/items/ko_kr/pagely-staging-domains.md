FastComments 위젯은 계정의 [도메인 구성 페이지](https://fastcomments.com/auth/my-account/configure-domains)에 등록된 도메인에서만 로드됩니다. 사이트가 열리는 모든 도메인을 추가하세요. 프로덕션, 스테이징, 프리뷰 호스트명을 포함합니다.

#### 프리뷰 URL

기본 도메인이 없는 앱은 프리뷰 모드에서 `*.pressdns.com` 서브도메인으로 제공되며, 프리뷰 URL에서는 모든 캐싱이 비활성화됩니다([프리뷰 모드 이해하기](https://support.pagely.com/hc/en-us/articles/360034968292-Understanding-Preview-Mode)). 프리뷰 URL에서 FastComments를 테스트하려면 해당 호스트명을 도메인 구성 페이지에 추가하세요.

#### 스테이징 사이트

Pagely 스테이징 사이트는 자체 기본 도메인을 가진 별도의 앱으로, 일반적으로 `staging.example.com`과 같은 서브도메인을 사용합니다([스테이징 환경 만들기](https://support.pagely.com/hc/en-us/articles/115001622571-Creating-a-Staging-Environment)). 스테이징 도메인을 도메인 구성 페이지에 추가하세요.

[Pagely Sync](https://support.pagely.com/hc/en-us/articles/203115924-Cloning-WordPress-Sites-with-Pagely-Sync)는 파일과 데이터베이스를 모두 복사하므로, 프로덕션에서 복제된 스테이징 사이트는 FastComments 플러그인 설정을 그대로 유지합니다. 그 결과 스테이징 사이트는 동일한 FastComments 계정을 사용하고 프로덕션과 동일한 댓글 스레드를 로드합니다. 플러그인이 WordPress 게시물 ID로 각 스레드를 식별하기 때문입니다. 스테이징에서 작성된 댓글은 프로덕션 사이트에 표시됩니다. 테스트 후 FastComments 검토 페이지에서 테스트 댓글을 제거하세요.

복사된 데이터베이스에는 플러그인을 FastComments에 연결하는 토큰도 포함되어 있으므로, 스테이징 사이트는 동일한 계정으로 자체 댓글 동기화를 실행합니다. 테스트 중이 아닐 때는 스테이징에서 플러그인을 비활성화하세요. 비활성화하면 스테이징 데이터베이스에서 토큰이 제거되고 해당 사이트의 동기화가 중지됩니다. 프로덕션 사이트에는 영향을 주지 않습니다.

#### 도메인 별칭

사이트가 Atomic의 앱 `Domains` 탭에서 추가한 추가 도메인으로 응답하는 경우([Atomic에서 도메인 별칭 추가하기](https://support.pagely.com/hc/en-us/articles/200237610-Adding-Domain-Aliases-in-Atomic)), 예를 들어 `www.example.com`과 같은 각 별칭도 도메인 구성 페이지에 추가하세요.
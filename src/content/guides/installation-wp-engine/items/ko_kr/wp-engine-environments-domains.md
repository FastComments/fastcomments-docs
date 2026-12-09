FastComments 위젯은 계정의 [도메인 구성 페이지](https://fastcomments.com/auth/my-account/configure-domains)에 등록된 도메인에서만 로드됩니다. 사이트가 열리는 모든 도메인을 추가하세요.

#### 환경 도메인

WP Engine 사이트는 Production, Staging, Development 환경을 가질 수 있습니다. 각 환경은 `environmentname.wpenginepowered.com` 형식의 기본 도메인을 가집니다([Manage Sites and Environments](https://wpengine.com/support/environments/)). 도메인 구성 페이지에 다음을 추가하세요:

- Production 환경의 커스텀 도메인(예: `example.com` 및 `www.example.com`).
- 플러그인이 활성화된 각 staging 또는 development 환경의 `environmentname.wpenginepowered.com` 도메인.
- 커스텀 도메인이 연결되기 전에 해당 도메인으로 사이트가 열리는 경우, production의 `environmentname.wpenginepowered.com` 도메인.

#### 환경 복사

User Portal에서 `Push to` 또는 `Pull from`으로 만든 복사본은 `Full`을 선택하거나 `Custom`에서 데이터베이스 테이블을 선택한 경우 데이터베이스를 포함합니다([Copy an Environment](https://wpengine.com/support/copy-site/)). 데이터베이스에는 FastComments 플러그인 설정과 플러그인을 FastComments 계정에 연결하는 토큰이 포함되어 있습니다. 플러그인은 각 스레드를 WordPress 게시물 ID로 식별하기 때문에 production에서 복사된 staging 환경은 production과 동일한 댓글 스레드를 로드합니다.

버전 3.20.0부터 플러그인은 사이트가 연결되었던 주소와 다른 주소에서 실행되고 있음을 감지합니다. 해당 환경에서 댓글 및 사용자 동기화를 중지하고 WordPress 관리자 화면에 세 가지 선택지가 있는 알림을 표시합니다:

- `This is a copy`: 이 환경에서는 동기화가 꺼진 상태로 유지되며 댓글은 읽기 전용입니다. staging 및 development 환경에서 이 옵션을 사용하세요.
- `The site moved`: 연결이 이 주소로 이동하고 여기서 동기화가 재개됩니다. 이전 주소의 사이트는 동기화가 중지됩니다.
- `This is a new site`: 사이트가 FastComments에서 연결 해제되고 설정이 다시 시작됩니다. WordPress의 댓글은 유지됩니다.

관리자가 선택하기 전까지 복사본 방문자는 여전히 댓글을 작성할 수 있으며, 해당 댓글은 production 사이트에 표시됩니다. 예외적으로 WordPress가 `production` 이외의 환경 유형을 보고하는 환경에서는 선택이 이루어지기 전까지 댓글이 읽기 전용입니다. production을 환경에 처음 복사한 후에는 `This is a copy`를 선택하세요.

플러그인이 연결된 후 production 환경의 WordPress 주소를 `environmentname.wpenginepowered.com` 도메인에서 커스텀 도메인으로 변경하는 것도 주소 변경에 해당합니다. 그동안 production 환경에서는 댓글이 계속 작동합니다. 동기화를 재개하려면 `The site moved`를 선택하세요.

주소와 관계없이 환경을 일시 중지 상태로 유지하려면 해당 환경의 `wp-config.php`에 `define('FASTCOMMENTS_SAFE_MODE', true);`를 추가하세요. 해당 줄이 제거될 때까지 동기화는 꺼진 상태로 유지되며 댓글은 읽기 전용입니다.

캐시 제외와 같은 WP Engine 구성은 환경 간에 복사되지 않습니다. 각 환경에서 `Alternate cron` 토글을 개별적으로 확인하세요.
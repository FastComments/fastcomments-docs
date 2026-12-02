FastComments 위젯은 계정의 [도메인 구성 페이지](https://fastcomments.com/auth/my-account/configure-domains)에 등록된 도메인에서만 로드됩니다. 사이트가 열리는 모든 도메인을 추가하세요.

#### 환경 도메인

WP Engine 사이트는 Production, Staging, Development 환경을 가질 수 있습니다. 각 환경에는 `environmentname.wpenginepowered.com` 형식의 기본 도메인이 있습니다([사이트 및 환경 관리](https://wpengine.com/support/environments/)). 도메인 구성 페이지에 다음을 추가하세요:

- Production 환경의 커스텀 도메인(예: `example.com` 및 `www.example.com`).
- 플러그인이 활성화된 각 staging 또는 development 환경의 `environmentname.wpenginepowered.com` 도메인.
- 커스텀 도메인이 연결되기 전에 해당 도메인으로 사이트가 열리는 경우, Production의 `environmentname.wpenginepowered.com` 도메인.

#### 환경 복사

User Portal에서 `Push to` 또는 `Pull from`으로 만든 복사본은 `Full`을 선택하거나 `Custom`에서 데이터베이스 테이블을 선택한 경우 데이터베이스를 포함합니다([환경 복사](https://wpengine.com/support/copy-site/)). 데이터베이스에는 FastComments 플러그인 설정이 포함되어 있으므로, production에서 복사한 staging 환경은 동일한 FastComments 계정을 사용하며 production과 동일한 댓글 스레드를 로드합니다. 플러그인은 WordPress post ID로 각 스레드를 식별하기 때문입니다. Staging에 게시된 댓글은 production 사이트에 나타납니다. 테스트 후 FastComments 검토 페이지에서 테스트 댓글을 제거하세요.

복사된 데이터베이스에는 플러그인을 FastComments에 연결하는 토큰도 포함되어 있으므로, 복사본은 동일한 계정으로 자체 댓글 동기화를 실행합니다. 테스트 중이 아닐 때는 staging 및 development 환경에서 플러그인을 비활성화하세요. 비활성화하면 해당 환경의 데이터베이스에서 토큰이 제거되고 그곳에서의 동기화가 중단됩니다. Production 사이트는 변경되지 않습니다.

캐시 제외와 같은 WP Engine 구성은 환경 간에 복사되지 않습니다. 각 환경에서 `Alternate cron` 토글을 개별적으로 확인하세요.
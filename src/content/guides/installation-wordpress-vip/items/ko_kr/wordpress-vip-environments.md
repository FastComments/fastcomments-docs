WordPress VIP 애플리케이션은 하나의 프로덕션 환경을 가지며, 비프로덕션 환경을 여러 개 둘 수 있습니다. 각 새 환경에는 편의 도메인이라 불리는 `go-vip.net` 또는 `go-vip.co`의 서브도메인이 제공됩니다. 비프로덕션 환경은 편의 도메인을 유지하거나 커스텀 도메인을 사용할 수 있습니다. 프로덕션 환경은 출시를 위해 반드시 커스텀 도메인을 사용해야 합니다([Convenience domain](https://docs.wpvip.com/domains/convenience-domains/)).

#### 데이터 동기화

데이터 동기화는 한 환경의 전체 데이터베이스를 다른 환경으로 복사하고, 원본 환경의 도메인을 대상 환경의 도메인으로 교체합니다([Data sync between environments](https://docs.wpvip.com/databases/data-sync-between-environments/)). 데이터베이스에는 FastComments 플러그인 설정과 플러그인을 FastComments 계정에 연결하는 토큰이 포함되어 있습니다. 프로덕션에서 동기화된 환경은 프로덕션과 동일한 댓글 스레드를 로드합니다. 플러그인이 각 스레드를 WordPress 게시물 ID로 식별하기 때문입니다.

버전 3.20.0부터 플러그인은 사이트가 처음 연결된 주소와 다른 주소에서 실행되고 있음을 감지합니다. 이 감지는 도메인 교체의 영향을 받지 않습니다. 플러그인은 해당 환경에서 댓글과 사용자 동기화를 중지하고, WordPress 관리자 화면에 세 가지 선택지가 있는 알림을 표시합니다:

- `This is a copy`: 동기화는 꺼진 상태로 유지되며, 이 환경에서는 댓글이 읽기 전용입니다. 비프로덕션 환경에서 이 옵션을 사용하세요.
- `The site moved`: 연결이 이 주소로 이동되며 여기서 동기화가 재개됩니다. 이전 주소의 사이트는 동기화가 중지됩니다.
- `This is a new site`: 사이트가 FastComments에서 연결 해제되고 설정이 다시 시작됩니다. WordPress의 댓글은 유지됩니다.

선택이 이루어지기 전까지는 비프로덕션 환경에서 댓글이 읽기 전용입니다. `wp_get_environment_type()`은 해당 환경에서 `development`, `staging`, 또는 `local`을 반환하며, 플러그인은 `production`이 아닌 모든 환경 유형에서 주소가 변경된 경우 댓글을 읽기 전용으로 만듭니다.

선택 사항은 해당 환경의 데이터베이스에 저장됩니다. 프로덕션에서의 다음 데이터 동기화가 이를 덮어쓰며, 알림이 다시 나타납니다.

#### 비프로덕션 환경을 읽기 전용으로 유지하기

모든 비프로덕션 환경에서 데이터 동기화 후마다 선택하지 않고 FastComments를 일시 중지하려면 `/vip-config/vip-config.php`에서 `FASTCOMMENTS_SAFE_MODE`를 정의하세요:

[inline-code-attrs-start title = '/vip-config/vip-config.php'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
if ( defined( 'VIP_GO_APP_ENVIRONMENT' ) && 'production' !== VIP_GO_APP_ENVIRONMENT ) {
    define( 'FASTCOMMENTS_SAFE_MODE', true );
}
[inline-code-end]

이 상수가 `true`로 설정되면 동기화가 꺼지고, 기존 댓글은 읽기 전용으로 표시되며, 알림이 필요하지 않습니다. 상수가 `true`인 환경에서는 FastComments 설정을 완료할 수 없습니다.

#### 비프로덕션 환경에서 댓글 작성 테스트하기

댓글 작성을 테스트하려면 해당 환경에서 `FASTCOMMENTS_SAFE_MODE`를 정의하지 않은 채로 두세요. 해당 환경의 데이터베이스가 연결된 프로덕션 환경에서 복사된 것이라면 `This is a new site`를 선택하세요. 그런 다음 설정을 실행하고 해당 환경을 별도의 FastComments 계정에 연결하여, 테스트 댓글이 프로덕션 댓글 스레드에 추가되지 않도록 하세요.

#### 사이트 출시하기

VIP Dashboard에서 커스텀 도메인을 기본 도메인으로 설정하면 데이터베이스의 편의 도메인이 교체됩니다. 프로덕션 환경이 편의 도메인을 사용 중일 때 플러그인이 연결되었다면, 이는 주소 변경에 해당합니다. 방문자는 여전히 프로덕션 환경에서 댓글을 작성할 수 있지만, 동기화는 일시 중지됩니다. WordPress 관리자 화면에서 `The site moved`를 선택하여 동기화를 재개하세요.
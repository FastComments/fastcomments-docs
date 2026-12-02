#### Kinsta 도메인

FastComments는 계정의 [도메인 구성 페이지](https://fastcomments.com/auth/my-account/configure-domains)에 등록된 도메인에서만 로드됩니다. 사이트가 제공되는 각 도메인을 추가하세요:

- 사이트의 커스텀 도메인(예: `example.com`).
- 방문자나 테스터가 사용하는 경우 임시 도메인인 `sitename.kinsta.cloud`. MyKinsta의 사이트 `Domains` 페이지에 나열되어 있습니다.
- 스테이징에서 FastComments를 테스트하는 경우 스테이징 환경 도메인. 표준 스테이징 환경은 `stg-sitename-environmentname.kinsta.cloud`를 사용하고 프리미엄 스테이징 환경은 `env-sitename-environmentname.kinsta.cloud`를 사용합니다. 이전 스테이징 환경은 `staging-sitename.kinsta.cloud`를 사용할 수 있습니다.

#### 스테이징 환경

Kinsta 스테이징 환경은 라이브 사이트의 복사본입니다. Kinsta의 전체 페이지 캐시는 스테이징에서 기본적으로 비활성화되어 있으며, 라이브 환경의 서버 cron 작업은 스테이징에서 활성화되지 않습니다([Kinsta 문서: 스테이징 환경](https://kinsta.com/docs/wordpress-hosting/staging-environment/)).

이미 FastComments가 실행 중인 라이브 사이트에서 스테이징 환경이 생성되면, 복사된 데이터베이스에는 플러그인 설정과 FastComments 계정에 연결하는 토큰이 포함됩니다.

플러그인은 도메인이 아닌 게시물 ID로 게시물의 댓글 스레드를 식별합니다. 사이트의 스테이징 복사본에 있는 게시물은 라이브 사이트의 게시물과 동일한 댓글 스레드를 표시하며, 스테이징에서 작성된 댓글은 라이브에 나타납니다. 테스트 댓글은 FastComments 검토 대시보드에서 삭제하세요.

복사된 토큰을 통해 스테이징 사이트는 동일한 계정으로 자체 댓글 동기화를 실행할 수 있습니다. 테스트 중이 아닐 때는 스테이징에서 플러그인을 비활성화하세요. 비활성화하면 스테이징 데이터베이스에서 토큰이 제거되고 해당 환경에서의 동기화가 중지됩니다. 라이브 사이트에는 영향을 주지 않습니다.

#### 스테이징을 라이브로 푸시

Kinsta는 스테이징에서 라이브로 파일, 데이터베이스 또는 둘 다를 푸시할 수 있습니다. 데이터베이스를 푸시하면 라이브 데이터베이스가 대체되며, 스테이징 환경이 생성된 이후 라이브 사이트에서 이루어진 댓글 및 기타 변경 사항은 손실됩니다.

FastComments 플러그인을 스테이징에서 라이브로 이동하려면 `Files`만 푸시한 다음, 라이브 사이트에서 플러그인을 활성화하고 FastComments 설정을 실행하세요. 라이브에서 설정을 실행하면 라이브 사이트의 현재 댓글이 업로드됩니다.
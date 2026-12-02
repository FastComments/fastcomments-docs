#### 플랫폼 도메인

각 Pantheon 환경은 플랫폼 도메인에서 제공됩니다:

- Dev: `dev-<site>.pantheonsite.io`
- Test: `test-<site>.pantheonsite.io`
- Live: `live-<site>.pantheonsite.io`
- Multidev: `<env>-<site>.pantheonsite.io`

FastComments는 계정의 [도메인 구성 페이지](https://fastcomments.com/auth/my-account/configure-domains)에 등록된 도메인에서만 로드됩니다. Live 사이트의 커스텀 도메인과, FastComments가 활성화된 상태로 사이트를 확인하는 각 플랫폼 도메인을 추가하세요.

#### 환경 간 코드와 콘텐츠

코드는 Dev에서 Test, Live로 배포를 통해 올라갑니다. 콘텐츠는 아래로 내려갑니다: 각 환경은 자체 데이터베이스와 파일을 가지며, Test와 Dev는 Live 데이터베이스의 복사본으로 새로 고침할 수 있습니다. 따라서 FastComments 플러그인 또는 모듈은 각 환경에서 활성화해야 하며, 설정은 환경별로 저장됩니다.

Test 또는 Dev가 Live 데이터베이스의 복사본을 받으면, 그 복사본에는 Live에 저장된 FastComments 설정도 포함됩니다.

#### Dev와 Test의 댓글 스레드

페이지의 댓글 스레드는 도메인이 아닌 콘텐츠 ID로 식별됩니다. WordPress 플러그인은 post ID를 사용하고, Drupal 모듈은 필드가 커스텀 식별자를 설정하지 않는 한 `drupal-<entity type>-<entity ID>`를 사용합니다. Dev 또는 Test가 Live 데이터베이스의 복사본을 가지고 동일한 FastComments 계정을 사용하는 경우, Dev 또는 Test의 게시물은 Live와 동일한 댓글 스레드를 표시하며, 거기에 작성된 댓글은 Live에도 나타납니다. 테스트 댓글은 FastComments 검토 대시보드에서 삭제하세요.

WordPress에서는 복사된 데이터베이스에 플러그인을 FastComments에 연결하는 토큰도 포함되므로, Dev 또는 Test 사이트는 동일한 계정으로 자체 댓글 동기화를 실행합니다. 테스트 중이 아닐 때는 Dev와 Test에서 플러그인을 비활성화하세요. 비활성화하면 해당 환경의 데이터베이스에서 토큰이 제거되고 그곳의 동기화가 중단됩니다. Live에는 영향을 주지 않습니다.

#### 휴면 환경

Pantheon Cron은 유휴 상태로 종료(spin down)된 환경에서는 실행되지 않습니다. WordPress에서는 플러그인의 동기화가 종료된 환경에서는 실행되지 않습니다. 위젯은 cron에 의존하지 않습니다.
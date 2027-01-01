WordPress VIP에서는 코드로 플러그인을 활성화하는 것을 권장합니다. 코드로 활성화되지 않은 플러그인은 WordPress 관리자 화면의 `Plugins` 화면에서 활성화할 수 있습니다.

#### 코드로 활성화하기

다음 줄을 `/client-mu-plugins/plugin-loader.php`에 추가하고 플러그인과 동일한 브랜치에 커밋하세요:

[inline-code-attrs-start title = '/client-mu-plugins/plugin-loader.php'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );
[inline-code-end]

메인 파일의 경로가 필요합니다. `wpcom_vip_load_plugin( 'fastcomments' )`는 `fastcomments/fastcomments.php` 또는 `fastcomments/plugin.php`를 찾지만, 이 플러그인에는 해당 파일이 없습니다.

배포 후에는 `Plugins` 화면에서 FastComments가 코드를 통해 활성화된 것으로 표시되며, `Activate` 및 `Deactivate` 링크가 나타나지 않습니다.

코드로 활성화된 플러그인에는 활성화 훅이 실행되지 않습니다([Activate a plugin through code](https://docs.wpvip.com/plugins/activate-plugins-through-code/)). FastComments 플러그인은 활성화 훅에 의존하지 않습니다. 로드된 후 첫 번째 WordPress 요청 시 데이터베이스 테이블을 생성하고 동기화 이벤트를 예약하므로, 먼저 `Plugins` 화면에서 활성화할 필요가 없습니다.

#### Plugins 화면에서 활성화하기

`plugin-loader.php`에 해당 줄을 추가하지 않은 경우, 각 환경의 WordPress 관리자에서 `Plugins`로 이동하여 FastComments 아래의 `Activate`를 클릭하세요. 이 활성화 정보는 해당 환경의 데이터베이스에 저장되므로, 다른 환경에서 데이터를 동기화하면 덮어써집니다.

#### 멀티사이트

`wpcom_vip_load_plugin()`으로 로드된 플러그인은 멀티사이트 네트워크의 모든 사이트에서 활성화됩니다. 각 사이트는 FastComments와 별도로 연결되며, 관리자가 해당 사이트에서 FastComments 설정을 열기 전까지는 FastComments에 접속하지 않습니다. 연결되지 않은 사이트는 WordPress 댓글 시스템을 유지합니다.

선택한 사이트에서만 플러그인을 로드하려면 사이트 ID를 확인하세요:

[inline-code-attrs-start title = '선택한 네트워크 사이트에서 플러그인 로드하기'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
if ( in_array( get_current_blog_id(), array( 2, 5 ), true ) ) {
    wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );
}
[inline-code-end]
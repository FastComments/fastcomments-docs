사이트의 현재 댓글이 데이터베이스에 포함되어 있으므로 프로덕션 환경에서 설정을 실행하십시오.

WordPress 관리자 화면에서 메뉴의 `FastComments`를 클릭하십시오. 설정에는 관리자와 같이 `manage_options` 권한을 가진 사용자가 필요합니다. 설정 과정에서 계정이 EU에 있는지 묻고, 사이트를 FastComments 계정에 연결하며, 사이트의 기존 WordPress 댓글을 업로드할 수 있습니다. 업로드가 완료될 때까지 설정 페이지를 열어 두십시오. 각 설정 단계에 대한 설명은 [WordPress 가이드](/guide-installation-wordpress.html)에 나와 있습니다.

사이트가 아직 출시되지 않았다면, 설정을 실행하기 전에 커스텀 도메인을 기본 도메인으로 설정하십시오. 플러그인은 연결 시점에 사이트의 주소를 기록하며, 이후 주소가 변경되면 관리자가 확인할 때까지 동기화가 일시 중지됩니다. 자세한 내용은 [환경 및 데이터 동기화](#wordpress-vip-environments)를 참조하십시오.

#### 네이티브 WordPress 댓글

설정이 완료되면 테마의 댓글 섹션 대신 FastComments 위젯이 표시됩니다. `wp-comments-post.php`로의 요청과 WordPress REST API를 통한 댓글 생성은 `403` 응답으로 거부됩니다. 댓글은 FastComments에서 검토되며, WordPress 관리자 메뉴의 `Comments` 항목은 `FastComments`로 대체됩니다.

Akismet과 같이 네이티브 WordPress 댓글 폼을 필터링하는 스팸 플러그인은 FastComments를 통해 게시된 댓글을 검사하지 않습니다. FastComments에는 자체 [스팸 감지](/guide-moderation.html#spam-detection) 기능이 있습니다.

WordPress에서 `Allow comments`가 꺼져 있는 게시물의 경우, 테마가 해당 게시물에 대해 댓글 템플릿을 출력한다면 기존 댓글이 읽기 전용으로 표시됩니다.
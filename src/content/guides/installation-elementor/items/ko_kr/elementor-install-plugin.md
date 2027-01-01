WordPress 관리자 화면에서 `Plugins > Add Plugin`으로 이동하고, `FastComments`를 검색한 후 `Install Now`를 클릭하고 이어서 `Activate`를 클릭합니다. 관리자 메뉴에서 `FastComments`를 클릭하여 설정을 완료하면 사이트가 FastComments 계정에 연결되고 사이트의 기존 WordPress 댓글을 업로드할 수 있습니다. 설정, 검토, 알림 및 SSO에 대한 내용은 [WordPress 가이드](/guide-installation-wordpress.html)에 설명되어 있습니다.

설정이 완료되면 플러그인이 WordPress 댓글 템플릿의 출력을 FastComments 위젯으로 대체합니다. 이는 테마의 포스트 템플릿과 Elementor의 Post Comments 위젯을 포함하여 댓글 템플릿을 출력하는 모든 위치에 적용됩니다. Elementor에는 FastComments 코드가 추가되지 않습니다.

각 포스트는 WordPress 포스트 ID로 식별되는 자체 댓글 스레드를 가집니다. 테마의 템플릿과 Elementor 템플릿 간에 전환하거나 포스트의 URL을 변경해도 스레드는 변경되지 않습니다.
1. [Add the Plugin to the Repository](#wordpress-vip-add-plugin)에 설명된 대로, 애플리케이션의 wpcomvip GitHub 저장소의 `/plugins` 디렉토리에 FastComments 플러그인을 추가합니다.
2. `/client-mu-plugins/plugin-loader.php`에 `wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );`을 추가하여 활성화합니다.
3. 프로덕션 데이터베이스의 복사본이 프로덕션 댓글 스레드에 게시되지 않도록 하려면, [Environments and Data Sync](#wordpress-vip-environments)에 설명된 대로 `/vip-config/vip-config.php`에서 비프로덕션 환경을 위해 `FASTCOMMENTS_SAFE_MODE`를 정의합니다.
4. 변경 사항을 비프로덕션 환경에 배포하는 브랜치에 병합하고 테스트한 후, 프로덕션에 배포하는 브랜치에 병합합니다.
5. 프로덕션 환경의 WordPress 관리자에서 메뉴의 `FastComments`를 클릭하고 설정을 완료합니다.
6. [도메인 구성 페이지](https://fastcomments.com/auth/my-account/configure-domains)에서 사이트의 도메인을 추가합니다.
7. 새 댓글 섹션을 즉시 표시해야 하는 게시물의 페이지 캐시를 삭제합니다. 다른 페이지는 캐시 항목이 만료될 때(기본값 30분 후) 업데이트됩니다.
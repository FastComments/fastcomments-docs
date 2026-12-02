1. WP Engine 환경의 WordPress 관리자 페이지에서 `Plugins > Add Plugin`으로 이동하여 `FastComments`를 검색한 후 플러그인을 설치하고 활성화합니다.
2. 관리자 메뉴에서 `FastComments`를 클릭하고 설정을 완료합니다.
3. 사이트의 도메인과, 테스트에 사용하는 모든 환경의 `environmentname.wpenginepowered.com` 도메인을 [도메인 구성 페이지](https://fastcomments.com/auth/my-account/configure-domains)에 추가합니다.
4. WordPress 관리자에서 `WP Engine > Caching > Clear All Caches`를 통해 페이지 캐시를 삭제하여 캐시된 페이지가 위젯을 로드하도록 합니다.
5. WP Engine User Portal에서 환경의 `Utilities` 페이지 아래에 있는 `Alternate cron`을 켜서 댓글 동기화가 일정에 따라 실행되도록 합니다.
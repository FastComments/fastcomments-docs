WordPress VIP에서는 플러그인을 WordPress 관리자 화면에서 설치, 업데이트 또는 삭제할 수 없습니다. 플러그인은 애플리케이션의 wpcomvip GitHub 저장소의 `/plugins` 디렉터리에 파일을 커밋하는 방식으로 추가합니다([플러그인 추가](https://docs.wpvip.com/plugins/installing-plugins/)). WordPress VIP는 플러그인마다 별도의 풀 리퀘스트를 요청합니다.

각 환경은 저장소의 한 브랜치에서 배포합니다. 브랜치는 VIP Dashboard의 선택된 환경에 대한 `Code > Repository Management`에서 확인할 수 있습니다. 다음 명령에서 `<repository>`를 저장소 이름으로, `<non-production-branch>`를 비프로덕션 환경에 배포하는 브랜치로 바꾸세요:

[inline-code-attrs-start title = 'FastComments 플러그인 추가'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
git clone git@github.com:wpcomvip/<repository>.git
cd <repository>
git checkout <non-production-branch>
git checkout -b add/fastcomments

curl -L -o /tmp/fastcomments.zip https://downloads.wordpress.org/plugin/fastcomments.zip
unzip /tmp/fastcomments.zip -d plugins/

git add plugins/fastcomments
git commit -m "Add FastComments plugin"
git push -u origin add/fastcomments
[inline-code-end]

아카이브는 [wordpress.org](https://wordpress.org/plugins/fastcomments/)의 최신 릴리스입니다. 압축을 풀면 `plugins/fastcomments`이 되며, 플러그인의 메인 파일은 `plugins/fastcomments/fastcomments-wordpress-plugin.php`입니다.

`add/fastcomments` 브랜치에서 비프로덕션 브랜치로 풀 리퀘스트를 생성하세요. 병합하면 해당 환경에 코드가 배포됩니다. 테스트 후, `add/fastcomments` 브랜치에서 프로덕션에 배포하는 브랜치로 두 번째 풀 리퀘스트를 생성하세요.

이 단계는 Default Deployment를 사용하는 환경에 적용됩니다. Custom Deployment를 사용하는 환경은 다른 저장소에서 코드를 배포합니다. 이 경우 해당 저장소의 `/plugins` 디렉터리에 플러그인을 추가하세요.

#### 파일시스템

WordPress VIP의 애플리케이션 컨테이너는 읽기 전용이며, 로컬 파일시스템에 파일을 쓰는 플러그인은 변경 없이는 작동하지 않습니다([플러그인 비호환성](https://docs.wpvip.com/plugins/incompatibilities/)). FastComments 플러그인은 파일을 쓰지 않습니다. 설정은 WordPress 옵션으로 저장하고, 동기화 상태는 사이트의 테이블 접두사가 붙은 두 개의 데이터베이스 테이블인 `fastcomments_comment_ids`와 `fastcomments_event_ids`에 저장합니다.

#### 아웃바운드 요청

플러그인과 FastComments 간의 모든 통신은 WordPress HTTP API를 통해 WordPress 서버에서 `fastcomments.com`(EU 계정의 경우 `eu.fastcomments.com`)으로 나가는 HTTPS 요청입니다. FastComments는 사이트로 인바운드 연결을 열지 않습니다.

플러그인은 설정 과정에서, 동기화가 실행될 때, 관리자가 플러그인의 동기화 및 SSO 설정을 사용할 때, 그리고 SSO가 활성화된 경우 WordPress 사용자가 생성되거나 변경될 때 이러한 요청을 보냅니다. 게시물을 렌더링하는 동안에는 FastComments에 요청을 보내지 않습니다. 댓글은 방문자의 브라우저가 로드합니다.
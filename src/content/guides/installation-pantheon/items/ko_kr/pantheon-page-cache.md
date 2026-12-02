Pantheon의 Global CDN은 전체 페이지를 캐시합니다. FastComments는 캐시 규칙이나 제외 설정 없이도 WordPress와 Drupal 모두에서 이와 함께 작동합니다.

#### 익명 방문자

WordPress 플러그인과 Drupal 모듈은 컨테이너 요소와 `cdn.fastcomments.com`에서 로드되어 `FastCommentsUI`를 호출하는 스크립트를 출력합니다. 댓글은 방문자의 브라우저에서 로드되며 HTML에 렌더링되지 않습니다. 페이지의 위젯 구성은 해당 페이지의 모든 익명 방문자에게 동일하므로, 캐시된 페이지는 모든 익명 방문자에게 정확하며 캐시를 지우지 않고도 새 댓글이 표시됩니다.

또한 Drupal 모듈은 출력에 `user` 캐시 컨텍스트와 `config:fastcomments.settings` 캐시 태그를 추가하므로, Drupal 자체의 렌더 캐시가 사용자별로 위젯을 다르게 처리하고 모듈 설정이 저장될 때 이를 무효화합니다.

#### 로그인한 사용자 및 SSO

SSO가 활성화되면 페이지 HTML에 로그인한 사용자의 SSO 페이로드가 포함됩니다. Global CDN은 세션 쿠키가 포함된 요청은 캐시하지 않습니다. Pantheon의 캐시 무효화 쿠키 패턴 목록에는 다음이 포함됩니다([Pantheon Docs: Working with Cookies](https://docs.pantheon.io/cookies)):

- `S+ESS[a-z0-9]+`: Drupal의 `SESS` 및 `SSESS` 세션 쿠키와 일치합니다.
- `wordpress[A-Za-z0-9_]*`: WordPress의 `wordpress_logged_in_` 쿠키와 일치합니다.

로그인한 사용자의 요청은 캐시를 우회하므로, SSO 페이로드가 캐시된 페이지에 저장되거나 다른 방문자에게 제공되는 일은 없습니다. 쿠키 목록은 Pantheon이 플랫폼 전체에 대해 설정하며 사이트별로 변경할 수 없습니다.

#### 캐시 지우기

FastComments를 활성화, 구성 또는 제거한 후에는 해당 환경의 캐시를 지우십시오:

- Site Dashboard에서 환경을 열고 `Clear Caches`를 클릭합니다. 이렇게 하면 환경의 캐시와 Global CDN이 지워집니다.
- Terminus 사용 시:

[inline-code-attrs-start title = '라이브 캐시 지우기'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus env:clear-cache <site>.live
[inline-code-end]

대시보드에서 Live로 배포할 때 `Clear Caches` 옵션이 배포 과정의 일부로 캐시를 지웁니다. FastComments 대시보드에서 수행한 위젯 사용자 지정은 캐시를 지울 필요가 없습니다. 위젯이 브라우저에서 이를 로드하기 때문입니다.
댓글 위젯은 확장 프로그램의 스크립트가 계정에서 허용된 위치에서 제공되는 경우에만 해당 확장 프로그램을 로드합니다. 그렇지 않으면 확장 프로그램은 건너뛰어지고 위젯의 나머지 부분은 정상적으로 로드됩니다.

확장 프로그램은 다음 중 하나에 해당하는 `path`를 가질 때 로드됩니다:

- <a href="https://fastcomments.com/auth/my-account/configure-domains" target="_blank">My Domains</a> 페이지에서 계정에 구성된 도메인인 경우.
- 허용된 스크립트에 추가한 스크립트인 경우.
- 허용된 도메인에 추가한 도메인 또는 그 하위 도메인인 경우.
- 개발을 위한 `localhost`인 경우.

#### 스크립트 및 도메인 허용하기

확장 프로그램을 자신의 사이트가 아닌 다른 곳(예: CDN)에서 호스팅하는 경우, <a href="https://fastcomments.com/auth/my-account/extension-sources" target="_blank">Extension Sources</a> 페이지에 해당 위치를 추가하세요. 이 페이지는 대시보드 메뉴에 없습니다. 대시보드 상단의 검색 상자에 `extension`을 입력하여 찾을 수도 있습니다. 이 페이지를 열려면 계정 관리자여야 합니다.

[app-screenshot-start url='/auth/my-account/extension-sources'; selector = '.content'; alt='허용된 스크립트 목록과 허용된 도메인 목록이 있는 Extension Sources 페이지, 각 항목마다 추가 필드가 있음'; title='Extension Sources' app-screenshot-end]

두 개의 목록이 있습니다:

- **Allowed Scripts**는 전체 `https` 주소로 스크립트를 하나 허용합니다. 예: `https://cdn.jsdelivr.net/gh/my-company/my-extension@1.0.0/my-extension.min.js`.
  쿼리 문자열은 무시되므로, 캐시를 우회하기 위해 `path`에 `?v=2` 같은 것을 추가할 수 있습니다.
- **Allowed Domains**은 도메인과 그 하위 도메인의 모든 스크립트를 허용합니다. 예: `static.example.com`.

각 목록은 최대 100개의 항목을 가질 수 있습니다. 이 항목들은 도메인으로 청구되지 않으며, My Domains에도 구성되어 있지 않은 한 해당 도메인에서 댓글 위젯을 사용할 수 없습니다.

변경 사항이 적용되기까지 최대 1분이 걸릴 수 있습니다.

#### 공개 CDN

확장 프로그램은 댓글 위젯의 모든 것을 읽고 변경할 수 있으므로, 신뢰할 수 있는 위치만 허용하세요.

`cdn.jsdelivr.net`, `unpkg.com`, `raw.githubusercontent.com` 같은 공개 CDN 및 파일 호스팅 서비스는 누구나 스크립트를 게시할 수 있기 때문에 도메인으로 추가할 수 없습니다. 대신 스크립트의 주소를 Allowed Scripts에 추가하고, CDN이 지원하는 경우 버전을 포함하세요.

#### API 사용하기

두 목록 모두 `Tenant` 객체의 일부이며, `allowedExtensionScripts`와 `allowedExtensionDomains`입니다. 테넌트를 <a href="/guide-api.html#tenant-post">생성</a>하거나 <a href="/guide-api.html#tenant-patch">업데이트</a>할 때 설정할 수 있습니다.

#### 내 확장 프로그램이 로드되지 않는 경우

다음을 확인하세요:

- `path`가 `https://`로 시작하는지.
- `path`의 도메인이 계정에 구성되어 있거나, 스크립트 또는 그 도메인이 Extension Sources 페이지에 등록되어 있는지.
- 위젯 구성의 `tenantId`가 확장 프로그램을 추가한 계정인지.
- Allowed Scripts의 주소가 사용하는 경로와 대소문자를 포함하여 동일한지.
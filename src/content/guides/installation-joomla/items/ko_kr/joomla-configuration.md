플러그인 설정은 `System > Manage > Plugins > Content - FastComments`에 있습니다. 모듈은 플러그인의 Tenant ID, 리전 및 SSO 설정을 사용하므로, 이곳이 이를 입력해야 하는 유일한 곳입니다.

<div class="screenshot white-bg">
    <div class="title">플러그인 설정</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-plugin-settings.webp" alt="플러그인 설정" />
</div>

## 플러그인 탭

| 설정 | 설명 |
|---|---|
| **Tenant ID** | [Settings > API/SSO](https://fastcomments.com/auth/my-account/api)에서 확인할 수 있는 FastComments Tenant ID입니다. 필수 항목입니다. |
| **API Secret** | 같은 페이지에서 확인할 수 있습니다. 보안 SSO, 페이지 동기화 및 작성자 이메일에 필요합니다. |
| **Data Region** | fastcomments.com 계정은 **United States**, eu.fastcomments.com 계정은 **European Union**을 선택하세요. **Custom**을 선택하면 전용 배포를 위한 CDN URL 및 Site URL 필드가 표시됩니다. |
| **Commenting Style** | Comments, Live Chat, Collab Chat, Collab Chat + Comments 또는 Image Chat. Commenting Styles 문서를 참조하세요. |
| **Comment Counts in Listings** | 카테고리, 블로그, 추천 및 아카이브 보기에서 각 아티클의 댓글 수를 표시합니다. |

## Where to Show 탭

| 설정 | 설명 |
|---|---|
| **Who Sees Comments** | 방문자가 댓글과 댓글 수를 보기 위해 필요한 조회 권한 수준입니다. 기본값은 Public입니다. |
| **Categories** | 모든 카테고리, 선택한 카테고리만, 또는 선택한 카테고리를 제외한 모든 카테고리. 하위 카테고리는 자동으로 포함되지 않습니다. |

**Who Sees Comments**를 사용하여 특정 사용자 그룹으로 댓글을 제한할 수 있습니다. 오른쪽 열에 있는 플러그인 자체의 **Access** 설정은 FastComments 웹훅이 게스트로 사이트에 접근하기 때문에 Public으로 유지해야 합니다.

각 아티클은 아티클 편집기의 FastComments 탭에서 이 규칙을 재정의할 수 있습니다. Per-Article Settings 문서를 참조하세요.

## 스레드 식별자

각 아티클의 댓글 스레드는 `joomla-article-<id>`로 식별되며, 아티클의 숫자 ID를 사용하므로 아티클의 제목, 별칭 또는 카테고리가 변경되어도 스레드는 동일하게 유지됩니다. 스레드와 함께 전송되는 페이지 URL은 `utm_source`와 같은 추적 매개변수가 제외된 아티클의 정규(canonical) URL입니다.

<sup>참고!</sup> 댓글 위젯은 단일 아티클 보기에서만 렌더링됩니다. 카테고리, 블로그, 추천 및 아카이브 보기에서는 **Comment Counts in Listings**가 켜져 있을 때 댓글 수가 표시됩니다.
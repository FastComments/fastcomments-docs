위젯의 스타일링 및 구성 옵션은 [커스터마이제이션 문서](/guide-customizations-and-configuration.html)에 설명되어 있습니다.

Next.js 라이브러리에서는 구성 옵션이 `FastComments` 컴포넌트의 props로 전달됩니다. VanillaJS 스크립트에서는 `window.FastCommentsUI`에 전달되는 객체에 추가됩니다. 많은 옵션은 FastComments 계정의 위젯 커스터마이제이션 페이지에서 코드 없이도 변경할 수 있습니다.

옵션은 FastComments 블록에서 가져올 수도 있습니다. 예를 들어, Block Library의 `fastcomments` 블록에 추가된 Boolean 필드는 `FastCommentsBlock`의 `block` prop에서 사용할 수 있으며, `readonly`라는 기술 이름을 가진 필드의 경우 `readonly={block.readonly}`와 같이 위젯에 전달할 수 있습니다. [새 답글 방지 및 투표 비활성화](/guide-customizations-and-configuration.html#readonly)를 참조하세요.

사이트에 로그인한 사용자를 댓글 작성자로 표시하려면 [FastComments Secure SSO](/guide-customizations-and-configuration.html#sso-secure)를 사용하세요. SSO 검증 해시는 FastComments API 시크릿으로 계산된 HMAC-SHA256 해시이므로, Next.js 서버 컴포넌트와 같은 서버 측 코드에서 생성되어 위젯에 전달되어야 합니다. 브라우저 JavaScript에서 계산하거나 클라이언트 측 코드에 API 시크릿을 포함하지 마세요.
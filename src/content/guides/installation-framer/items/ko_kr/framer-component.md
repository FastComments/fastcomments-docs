FastComments는 Framer Marketplace의 컴포넌트로 Framer에 설치됩니다. 코드가 전혀 필요 없으며, 댓글 스레드 크기에 맞춰 자동으로 조정되므로 고정 높이를 관리할 필요가 없습니다.

1. [Framer Marketplace의 FastComments](https://www.framer.com/marketplace/components/fastcomments/) 페이지를 열어 프로젝트에 추가합니다.
2. 컴포넌트를 페이지에 배치합니다. 모든 블로그 게시물이나 기타 CMS 항목에 각각 고유한 스레드를 제공하려면 CMS 컬렉션 페이지 템플릿에 배치하세요.
3. 컴포넌트를 선택한 상태에서 오른쪽 속성 패널에서 **Tenant ID**를 설정합니다. Tenant ID는 [fastcomments.com/auth/my-account/api-secret](https://fastcomments.com/auth/my-account/api-secret)에서 확인할 수 있습니다.
4. [사이트 도메인을 FastComments 계정에 추가](https://fastcomments.com/auth/my-account/configure-domains)합니다. `framer.website` 또는 `framer.app` 도메인을 사용하는 경우 해당 도메인도 포함한 후 사이트를 게시하세요.

<div class="screenshot white-bg">
    <div class="title">FastComments 컴포넌트 속성</div>
    <img class="screenshot-image" src="/images/installation-guides/framer-component-properties.png" alt="FastComments 컴포넌트 속성" />
</div>

Framer 캔버스에는 컴포넌트의 플레이스홀더가 표시됩니다. 실제 위젯은 미리보기 및 게시된 사이트에서 실행됩니다.
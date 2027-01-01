위젯에 다음과 같은 인증 오류가 표시될 수 있습니다:

<div class="screenshot white-bg">
    <div class="title">도메인 구성 누락</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="도메인 구성 누락" />
</div>

이 오류는 페이지의 도메인이 FastComments 계정에 허용된 도메인 목록에 없다는 것을 의미합니다.

Wagtail 사이트가 제공되는 도메인을 계정의 [도메인 구성 페이지](https://fastcomments.com/auth/my-account/configure-domains)에 추가하세요. 프로젝트에 `Settings` → `Sites` 아래에 여러 사이트가 있거나 별도의 스테이징 도메인이 있는 경우, 댓글을 로드해야 하는 각 도메인을 추가하세요.

위젯은 도메인으로 추가하지 않아도 `localhost`에서 작동합니다.
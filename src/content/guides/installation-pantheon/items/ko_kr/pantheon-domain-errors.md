위젯에 다음과 같은 인증 오류가 표시될 수 있습니다:

<div class="screenshot white-bg">
    <div class="title">도메인 구성 누락</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="도메인 구성 누락" />
</div>

이 오류는 페이지의 도메인이 FastComments 계정에 허용된 도메인 목록에 없다는 것을 의미합니다.

계정의 [도메인 구성 페이지](https://fastcomments.com/auth/my-account/configure-domains)에서 도메인을 추가하세요. Pantheon의 경우, 사이트가 해당 환경에서 조회되는 경우 `Environments and Domains`에 설명된 Dev, Test, Live 및 Multidev 환경의 `pantheonsite.io` 플랫폼 도메인도 포함됩니다.
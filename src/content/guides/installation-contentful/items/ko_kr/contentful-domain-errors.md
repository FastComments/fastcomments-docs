위젯에 다음과 같은 인증 오류가 표시될 수 있습니다:

<div class="screenshot white-bg">
    <div class="title">도메인 구성 누락</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="도메인 구성 누락" />
</div>

이 오류는 페이지의 도메인이 FastComments 계정에 허용된 도메인 목록에 없다는 것을 의미합니다.

Contentful 항목을 렌더링하는 프론트엔드의 도메인을 계정의 [도메인 구성 페이지](https://fastcomments.com/auth/my-account/configure-domains)에 추가하세요. 위젯은 프론트엔드 페이지에서 실행되므로 Contentful 자체 도메인은 추가할 필요가 없습니다. 스테이징 또는 프리뷰 배포와 같이 사이트가 다른 도메인에서도 제공되는 경우 해당 도메인도 추가하세요.
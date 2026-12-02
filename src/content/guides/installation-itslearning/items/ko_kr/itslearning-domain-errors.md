위젯에 다음과 같은 인증 오류가 표시될 수 있습니다:

<div class="screenshot white-bg">
    <div class="title">도메인 구성 누락</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="도메인 구성 누락" />
</div>

이 오류는 페이지의 도메인이 FastComments 계정에 허용된 도메인 목록에 없다는 것을 의미합니다.

itslearning에서의 LTI 실행은 `fastcomments.com`에서 제공하는 페이지의 댓글 스레드를 로드하므로, LTI 실행을 위해 itslearning 도메인을 추가할 필요는 없습니다.

다른 페이지에 FastComments 위젯 코드를 직접 임베드하는 경우, 해당 페이지의 도메인을 계정의 [도메인 구성 페이지](https://fastcomments.com/auth/my-account/configure-domains)에 추가하세요.
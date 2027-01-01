위젯에 다음과 같은 인증 오류가 표시될 수 있습니다:

<div class="screenshot white-bg">
    <div class="title">도메인 구성 누락</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="도메인 구성 누락" />
</div>

이 오류는 페이지의 도메인이 FastComments 계정에 허용된 도메인 목록에 없다는 것을 의미합니다.

댓글을 로드해야 하는 각 도메인을 계정의 [도메인 구성 페이지](https://fastcomments.com/auth/my-account/configure-domains)에 추가하세요:

- 게시된 주소로, `your-app.lovable.app` 형태입니다. Business 및 Enterprise 플랜의 워크스페이스는 `app-name.workspace-subdomain.lovable.app` 형태의 주소를 사용할 수 있습니다.
- 앱에 사용자 지정 도메인이 있는 경우 해당 도메인. Lovable은 유료 플랜에서 사용자 지정 도메인을 제공합니다. 사용자 지정 도메인이 기본 도메인으로 설정되면 `lovable.app` 주소와 앱의 다른 도메인들이 해당 도메인으로 리디렉션됩니다.
- 위젯이 미리보기에서도 로드되어야 하는 경우 미리보기 주소. 미리보기에는 자체 주소가 있습니다. 새 탭에서 미리보기를 열고 브라우저 주소 표시줄에서 호스트 이름을 복사하세요.

`lovable.app` 앞부분을 포함한 전체 호스트 이름을 추가하세요. 다른 Lovable 사용자들의 앱이 같은 도메인에 게시되므로 `lovable.app`만 단독으로 추가하지 마세요.

Lovable 프로젝트 설정에서 URL 서브도메인을 변경하면 게시된 앱이 새로운 `lovable.app` 주소로 이동합니다. 새 주소를 FastComments 계정에 추가하세요.
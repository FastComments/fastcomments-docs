FastComments는 사용자에게 이메일을 보내야 할 때가 있습니다. 특히 Secure SSO를 사용하지 않는 경우에 그렇습니다.

예를 들어 사용자가 처음 댓글을 작성할 때 계정이나 활동을 확인하는 경우가 있습니다. FastComments는
또한 댓글에 대한 답글 알림도 사용자에게 보냅니다.

FastComments가 사용자에게 이메일을 보낼 때는 기본적으로 `FastComments Robot`과 `noreply@fastcomments.com`을 From Name 및 Email로 사용합니다.

또한 이러한 이메일의 푸터에 당사의 로고를 사용합니다.

FastComments Flex, Pro 또는 Unlimited 플랜을 사용 중이라면, "My Domains 페이지"를 통해 도메인별로 이 모든 것을 사용자 지정할 수 있습니다:

[app-screenshot-start url='/auth/my-account/configure-domains'; selector = '.content form'; alt='From Name, From Email, 로고 업로드 필드가 있는 도메인별 이메일 설정 양식'; title='From Name, Email, 로고 사용자 지정' app-screenshot-end]

이메일에 표시되는 로고를 사용자 지정할 때는 업로드하는 크기가 이메일 푸터에 표시하고자 하는 크기와 동일해야 합니다.

### `From Domain` 사용자 지정 시

`From Domain`을 사용자 지정하는 경우, 이메일 제공업체와 클라이언트가 FastComments가 귀하를 대신하여 이메일을 보낼 수 있도록 승인되었음을 알 수 있어야 합니다. 그렇지 않으면,
`From Domain`을 정의하고 아래 단계를 따르지 않으면 이메일이 스팸으로 분류될 가능성이 높습니다.

#### 1. SPF 설정

FastComments가 귀하의 도메인으로 안전하게 이메일을 보낼 수 있도록 하려면 이를 허용하는 SPF 레코드를 추가해야 합니다.

`mail.fastcomments.com`과 `sib.fastcomments.com`이 귀하의 도메인으로 메일을 보낼 수 있도록 허용하는 SPF 레코드가 있는지 확인하세요.

이 작업 수행 방법에 대한 자세한 내용은 다음을 참조하세요: https://mailtrap.io/blog/multiple-spf-records/

#### 2. DKIM 설정

SPF 외에도 DKIM을 설정해야 합니다. DNS 구성이 준비되면 도메인 구성 페이지에서 "Show Advanced"를 클릭하여
도메인별 DKIM 설정을 표시할 수 있습니다.

또한 [API를 호출하여](/guide-api.html#domain-config-structure) DKIM 구성을 설정할 수도 있습니다.

### 수신 거부 링크

SSO를 사용하는 경우, 이메일 및 알림에 사용되는 수신 거부 기능은 [DomainConfigs API를 통해](/guide-api.html#domain-config-structure) 사용자 지정할 수 있습니다.

### 이메일 링크 난독화

사이트의 도메인 평판으로 인해 알림 이메일이 스팸함으로 들어가는 경우, "댓글 보기" 버튼을 귀하의 페이지로 직접 연결하는 대신 `fastcomments.com`을 통해 라우팅할 수 있습니다. 메일박스 제공업체는 이메일 본문의 모든 링크를 대상의 평판에 따라 평가하므로, 귀하의 도메인이 플래그된 경우 발송 설정이 아무리 깨끗하더라도 링크가 스팸 점수에 영향을 미칩니다.

My Domains 페이지의 "Show Advanced"에서 "Email Link Obfuscation" 섹션에서 이 기능을 활성화할 수 있습니다. 이 설정은 도메인별로 적용됩니다.

활성화하면 멘션, 답글, 새 댓글, 구독 페이지, 프로필 댓글, 다이제스트 이메일의 링크가 클릭 시 원본 페이지로 리디렉션되는 짧은 토큰으로 재작성됩니다. 대상은 귀하의 테넌트에 바인딩됩니다. 즉, 리디렉션은 구성된 도메인 중 하나와 호스트가 일치하는 URL로만 전달되며, 토큰은 30일 후 자동으로 만료됩니다.

클릭을 통해 이동하는 경험은 변하지 않습니다. 독자는 여전히 댓글이 스크롤된 상태로 귀하의 페이지에 도착합니다.
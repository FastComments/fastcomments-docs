`DomainConfig` 객체는 테넌트의 도메인에 대한 구성을 나타냅니다.

`DomainConfig` 객체의 구조는 다음과 같습니다:

[inline-code-attrs-start title = '도메인 구성 구조'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface DomainConfig {
    /** "fastcomments.com" 또는 "www.example.com"과 같은 URL이 아닌 도메인입니다. 특정 서브도메인으로 제한하려는 경우 서브도메인이 포함될 수 있습니다. 최대 1000자. **/
    domain: string
    /** 이메일을 보낼 때 사용되는 보내는 사람 이름(From-Name)입니다. **/
    emailFromName?: string
    /** 이메일을 보낼 때 사용되는 보내는 이메일 주소(From-Email)입니다. 이 속성에 사용된 도메인으로 mail.fastcomments.com이 이메일을 보낼 수 있도록 SPF가 설정되어 있는지 확인하십시오. **/
    emailFromEmail?: string
    /** 읽기 전용. 객체가 생성된 시점입니다. **/
    createdAt: string
    /** 이 도메인과 관련된 로고입니다. 이메일에 사용됩니다. HTTPS를 사용하십시오. **/
    logoSrc?: string
    /** 이 도메인과 관련된 더 작은 로고입니다. HTTPS를 사용하십시오. **/
    logoSrc100px?: string
    /** 전송되는 모든 이메일의 푸터에 사용되는 수신 거부 URL입니다. https여야 하며, 구성된 도메인 중 하나 또는 그 서브도메인에 있어야 합니다. "[userId]" 변수를 지원합니다. SSO 사용자는 이 URL로 직접 연결됩니다. 다른 사용자는 FastComments가 먼저 수신 거부 처리한 후 해당 URL로 리디렉션됩니다. 아래의 "이메일 사용자 지정을 위한 설정"을 참조하십시오. **/
    footerUnsubscribeURL?: string
    /** 전송되는 모든 이메일에 사용되는 헤더입니다. 예를 들어 전송률을 개선하기 위해 수신 거부 관련 헤더를 설정하는 데 유용합니다. List-Unsubscribe 항목은 "[userId]" 변수를 지원하며 SSO 사용자에게만 사용됩니다. **/
    emailHeaders?: Record<string, string>
    /** 모든 수신 거부 링크를 비활성화합니다. 권장하지 않으며, 전송률에 악영향을 줄 수 있습니다. **/
    disableUnsubscribeLinks?: boolean
    /** DKIM 구성입니다. **/
    dkim?: DomainConfigDKIM
}
[inline-code-end]

[inline-code-attrs-start title = 'DKIM 구성 구조'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface DomainConfigDKIM {
    /** DKIM 레코드의 도메인 이름입니다. **/
    domainName: string
    /** 사용할 DKIM 키 셀렉터입니다. **/
    keySelector: string
    /** PEM 형식의 공개 키입니다. GET 응답에서 반환됩니다. **/
    publicKey: string
    /** @deprecated 더 이상 API 응답에서 반환되지 않습니다. 하위 호환성을 위해 쓰기 시 허용됩니다. **/
    privateKey?: string
}
[inline-code-end]

### 인증 관련

도메인 구성은 귀하의 계정에서 어떤 사이트가 FastComments 위젯을 호스팅할 수 있는지 결정하는 데 사용됩니다. 이는 기본적인 인증 형태이며, 도메인 구성을 추가하거나 제거하면 프로덕션 환경에서 FastComments 설치의 가용성에 영향을 줄 수 있습니다.

해당 도메인을 비활성화하려는 의도가 없다면, 현재 사용 중인 도메인의 `Domain Config`에서 `domain` 속성을 제거하거나 업데이트하지 마십시오.

이는 [/auth/my-account/configure-domains](https://fastcomments.com/auth/my-account/configure-domains)에서 도메인을 제거하는 것과 동일한 동작을 합니다.

또한 `My Domains` UI에서 도메인을 제거하면 이 UI를 통해 추가되었을 수 있는 해당 도메인의 관련 구성도 함께 제거된다는 점에 유의하십시오.

### 이메일 사용자 지정 관련

이메일 푸터의 수신 거부 링크와 많은 이메일 클라이언트가 제공하는 원클릭 수신 거부 기능은 이 API를 통해 각각 `footerUnsubscribeURL`과 `emailHeaders`를 정의하여 구성할 수 있습니다.

`footerUnsubscribeURL`은 API 없이도 [My Domains](https://fastcomments.com/auth/my-account/configure-domains) 페이지의 **Show Advanced Options** 아래, 각 도메인의 **Unsubscribe Page** 섹션에서 설정할 수 있습니다.

`footerUnsubscribeURL`은 호스트가 구성된 도메인 중 하나 또는 그 서브도메인인 `https://` URL이어야 합니다. 예를 들어 `example.com`이 구성되어 있다면 `https://example.com/unsubscribed`와 `https://www.example.com/unsubscribed` 모두 허용됩니다. 다른 URL은 `footer-unsubscribe-url-invalid` 오류 코드와 함께 거부됩니다.

`footerUnsubscribeURL`의 동작 방식은 이메일을 받는 사용자에 따라 다릅니다:

- **SSO 사용자**는 `[userId]`가 해당 SSO 사용자 ID로 대체된 상태로 귀하의 URL로 직접 연결됩니다. 귀하의 사이트가 이들의 수신 거부를 처리해야 합니다. 예를 들어 API를 통해 `SSOUser`의 `optedInNotifications`를 `false`로 설정하는 방법이 있습니다.
- **그 외 모든 사용자**(예: 게스트 댓글 작성자)는 FastComments만이 해당 요청을 검증할 수 있기 때문에 먼저 FastComments로 연결됩니다. FastComments가 모든 댓글 알림 이메일에 대한 수신 거부를 처리한 후 귀하의 URL로 리디렉션하므로, 귀하의 사이트에서 확인 화면을 표시할 수 있습니다. 로그인이 필요하지 않습니다. 링크가 만료된 경우 FastComments는 리디렉션 대신 자체 오류 페이지를 표시합니다.

이메일 클라이언트의 원클릭 수신 거부는 모든 사용자에게 계속 작동합니다. SSO 사용자가 아닌 사용자는 항상 FastComments의 `List-Unsubscribe` 및 `List-Unsubscribe-Post` 헤더를 받습니다. `emailHeaders`가 자체 헤더를 정의한 경우에도 마찬가지인데, 이는 귀하의 엔드포인트가 이들의 요청을 검증할 방법이 없기 때문입니다. 이메일 클라이언트는 원클릭 요청을 백그라운드에서 보내므로 해당 요청은 리디렉션되지 않습니다.

### DKIM 관련

DKIM DNS 레코드를 정의한 후, 정의된 구조를 사용하여 DKIM 구성으로 DomainConfig를 업데이트하기만 하면 됩니다.
아직 itslearning 앱 라이브러리에 등록되지 않은 LTI 1.3 도구는 itslearning에 의해 등록되어야 합니다. itslearning의 개발자 문서에서는 두 가지 경로를 설명합니다:

- 앱 라이브러리 등록. 상호 고객이 요청하면 itslearning이 전역 앱 라이브러리에 도구를 추가합니다. 요청은 현지 itslearning 사무소를 통해 진행됩니다.
- 사이트 전용 등록. 자신의 사이트에만 자신의 앱을 등록하는 기능은 현지 itslearning 지원팀을 통해 활성화할 수 있습니다.

itslearning 지원 담당자에게 연락하여 FastComments에 대해 위 경로 중 하나를 요청하고, 아래 값을 제공하세요.

#### FastComments 도구 구성

itslearning은 도구 제공자에게 다음 값을 요청합니다:

| itslearning 필드 | FastComments 값 |
|---|---|
| Login URI | `https://fastcomments.com/lti/v1p3/login` |
| Redirection URI | `https://fastcomments.com/lti/v1p3/launch` |
| Target Link URI | `https://fastcomments.com/lti/v1p3/launch` |
| Public key (JWK Set URI) | `https://fastcomments.com/lti/v1p3/jwks` |

#### 개인정보 수준(Privacy Level)

itslearning의 도구 개인정보 수준 기본값은 Anonymous입니다. 사용자의 이름과 이메일을 전송하는 개인정보 수준을 요청하세요. FastComments는 이름을 댓글 작성자의 표시 이름으로 사용하고, 이메일은 알림에 사용합니다. 이름이 전송되지 않으면 댓글 작성자는 "LMS User"로 표시됩니다.

#### 배포 ID(Deployment ID)

itslearning은 고객 사이트별로 배포 ID를 생성하거나 도구에 하나의 전역 배포 ID를 사용할 수 있습니다. 귀하의 사이트에 대한 배포 ID를 요청하세요.

#### itslearning이 반환하는 값

등록 후 itslearning은 다음을 제공합니다:

- Client ID
- Issuer
- Authentication URL
- OAuth2 Access Token URL
- Public JWK Set URL
- Deployment ID

다음 단계를 위해 이 값들을 보관하세요.
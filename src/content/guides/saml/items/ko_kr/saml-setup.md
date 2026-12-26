FastComments에서 SAML 인증을 설정하려면 관리자 대시보드에서의 구성과 ID 공급자(IdP) 측의 설정이 모두 필요합니다.

### 사전 요구 사항

SAML을 구성하기 전에 다음 사항을 확인하세요:

- FastComments Flex, Pro 또는 Unlimited 플랜 (Creators 플랜에서는 SAML을 사용할 수 없음)
- FastComments 계정에 대한 관리자 권한
- ID 공급자에 대한 관리자 권한
- IdP의 SAML 메타데이터 또는 인증서 정보

### SAML 구성에 접근하기

1. [FastComments 관리자 대시보드](https://fastcomments.com/auth/my-account)에 로그인합니다
2. 왼쪽 사이드바에서 **API/SSO Settings**로 이동합니다
3. **SAML Config** 버튼을 클릭합니다

SAML Config 버튼이 보이지 않는 경우 다음을 확인하세요:
- 계정에 필요한 패키지(Flex, Pro 또는 Unlimited)가 있는지
- 관리자 권한이 있는지
- 사용자에게 API Admin 또는 Admin Admin 역할이 부여되어 있는지

### 기본 SAML 구성

#### SAML 인증 활성화

1. **Enable SAML Authentication** 체크박스를 선택합니다
2. 이렇게 하면 테넌트에 대해 SAML이 활성화되고 구성 필드가 표시됩니다

#### 필수 필드

**IdP Single Sign-On URL** *(필수)*
- 사용자가 인증을 위해 리디렉션될 URL입니다
- 일반적으로 ID 공급자가 제공합니다
- 예: `https://your-company.okta.com/app/fastcomments/sso/saml`

**IdP X.509 Certificate** *(필수)*
- ID 공급자의 공개 인증서입니다
- SAML 응답의 진위 여부를 확인하는 데 사용됩니다
- BEGIN/END 마커가 포함된 전체 인증서를 입력해야 합니다
- 예시 형식:
```
-----BEGIN CERTIFICATE-----
MIICXjCCAcegAwIBAgIBADANBgkqhkiG9w0BAQsFADA...
-----END CERTIFICATE-----
```

#### 선택 필드

**IdP Entity ID / Issuer**
- ID 공급자를 식별합니다
- 비워 두면 FastComments URL이 기본값으로 사용됩니다
- IdP에 구성된 issuer와 일치해야 합니다

### 고급 구성

#### 보안 설정

**Signature Algorithm**
- 기본값은 SHA-256입니다 (권장)
- 옵션: SHA-1, SHA-256, SHA-512
- IdP의 구성과 일치해야 합니다

**Digest Algorithm**
- 기본값은 SHA-256입니다 (권장)
- SAML 응답의 다이제스트 계산에 사용됩니다
- IdP의 구성과 일치해야 합니다

**Name ID Format**
- 기본값은 이메일 주소 형식입니다
- 사용자 식별자의 형식을 결정합니다
- 일반적인 옵션: Email Address, Persistent, Transient

#### 암호화 (선택 사항)

**Private Key for Decryption**
- IdP가 SAML 어설션을 암호화하는 경우에만 필요합니다
- 복호화에 사용되는 개인 키를 붙여넣습니다
- 대부분의 배포에서는 어설션 암호화가 필요하지 않습니다

### 구성 저장

1. 모든 설정이 정확한지 검토합니다
2. **Save SAML Configuration**을 클릭합니다
3. 시스템이 구성을 검증합니다
4. 성공하면 확인 메시지가 표시됩니다

### 다음 단계

FastComments SAML 구성을 저장한 후:

1. 서비스 공급자(Service Provider) 정보를 사용하여 ID 공급자를 구성합니다
2. 인증 흐름을 테스트합니다
3. 필요에 따라 사용자 역할과 권한을 설정합니다

SAML이 활성화되면 IdP 구성에 필요한 서비스 공급자 정보가 표시됩니다.
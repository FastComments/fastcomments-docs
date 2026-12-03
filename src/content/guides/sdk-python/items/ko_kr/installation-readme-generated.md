### GitHub에서 설치하기

릴리스 태그에서 직접 설치합니다(권장, 완전히 재현 가능):

```bash
pip install git+https://github.com/fastcomments/fastcomments-python.git@v3.1.2
```

빌드를 결정적으로 만들려면 브랜치 대신 태그를 고정하세요. 동일한 형식은 `requirements.txt`에서도 사용할 수 있습니다:

```
fastcomments @ git+https://github.com/fastcomments/fastcomments-python.git@v3.1.2
```

각 태그가 지정된 [GitHub Release](https://github.com/FastComments/fastcomments-python/releases)에는 바이너리 아티팩트를 직접 설치하고 싶은 경우를 대비해 빌드된 wheel 파일도 첨부되어 있습니다.

### 라이브러리 구성

이 라이브러리는 두 개의 모듈로 구성됩니다: 생성된 API 클라이언트와, SSO 지원을 포함하여 API 작업을 더 쉽게 만들어주는 직접 작성된 유틸리티를 담고 있는 핵심 Python 라이브러리입니다.

- [API 클라이언트 라이브러리 문서](https://github.com/FastComments/fastcomments-python/blob/main/client/README.md)
- [SSO 예제를 포함한 핵심 라이브러리 문서](https://github.com/FastComments/fastcomments-python/blob/main/sso/README.md)

### 공개 API vs 보안 API

API 클라이언트에는 `DefaultApi`, `PublicApi`, `ModerationApi` 세 가지 클래스가 있습니다. `DefaultApi`는 API 키가 필요한 메서드를 포함하며, `PublicApi`는 인증 없이 브라우저/모바일 기기 등에서 직접 호출할 수 있는 메서드를 포함합니다. `ModerationApi`는 실시간 및 빠른 검토(moderation)를 위한 광범위한 API 모음을 제공합니다. 모든 `ModerationApi` 메서드는 `sso` 매개변수를 받으며, SSO 또는 FastComments.com 세션 쿠키를 통해 인증할 수 있습니다.
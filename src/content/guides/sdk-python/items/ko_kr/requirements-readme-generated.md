- Python >= 3.8

기본 설치는 순수 표준 라이브러리(pure-stdlib)로 구성되어 있으며 SSO 유틸리티를 제공합니다. 생성된 API 클라이언트(`DefaultApi`/`PublicApi`/`ModerationApi`)에는 `client` extra가 필요하며, 이는 `urllib3 >= 1.25.3`, `python-dateutil >= 2.8.2`, `pydantic >= 2.0.0`, `typing-extensions >= 4.0.0`을 함께 설치합니다:

```bash
pip install "fastcomments[client] @ git+https://github.com/fastcomments/fastcomments-python.git@v4.0.0"
```
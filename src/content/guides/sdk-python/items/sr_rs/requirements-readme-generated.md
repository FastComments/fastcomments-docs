- Python >= 3.8

Основна инсталација је чисто stdlib и пружа SSO алатке. Генерисани
API клијент (`DefaultApi`/`PublicApi`/`ModerationApi`) захтева `client` екстру,
која повлачи `urllib3 >= 1.25.3`, `python-dateutil >= 2.8.2`,
`pydantic >= 2.0.0` и `typing-extensions >= 4.0.0`:

```bash
pip install "fastcomments[client] @ git+https://github.com/fastcomments/fastcomments-python.git@v4.0.0"
```
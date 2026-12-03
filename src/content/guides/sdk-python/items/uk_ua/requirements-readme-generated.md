- Python >= 3.8

Базова інсталяція використовує лише стандартну бібліотеку та надає утиліти SSO. Згенерований
API-клієнт (`DefaultApi`/`PublicApi`/`ModerationApi`) потребує додаткової залежності `client`,
яка підтягує `urllib3 >= 1.25.3`, `python-dateutil >= 2.8.2`,
`pydantic >= 2.0.0` та `typing-extensions >= 4.0.0`:

```bash
pip install "fastcomments[client] @ git+https://github.com/fastcomments/fastcomments-python.git@v4.0.0"
```
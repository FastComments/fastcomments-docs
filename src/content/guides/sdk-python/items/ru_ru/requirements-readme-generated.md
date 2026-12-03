- Python >= 3.8

Базовая установка использует только стандартную библиотеку и предоставляет утилиты SSO. Сгенерированному
API-клиенту (`DefaultApi`/`PublicApi`/`ModerationApi`) требуется дополнение `client`,
которое устанавливает `urllib3 >= 1.25.3`, `python-dateutil >= 2.8.2`,
`pydantic >= 2.0.0` и `typing-extensions >= 4.0.0`:

```bash
pip install "fastcomments[client] @ git+https://github.com/fastcomments/fastcomments-python.git@v3.1.1"
```